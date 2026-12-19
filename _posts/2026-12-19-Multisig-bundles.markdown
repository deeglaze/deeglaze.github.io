---
layout: post
title: "Making sense of multiple signatures"
date: 2026-12-19 12:43:00 PDT
categories: musings standards cryptography
---

# Counting bundle signatures in Open Policy Agent

I wanted to add multi-signature verification to bundles so I can do composite signatures ahead of any JOSE RFCs allow for that in a single signature.
Any sure, let's also say that different stages of bundle promotion to release need to carry each stage's endorsement, so that this blog post isn't just fodder for the composite signing holy war.
Should be easy, right?
[Relevant cryptography blog post from Sophie Schmieg](https://keymaterial.net/2026/06/18/on-hybrid-signatures/), whom I like to consider a friend from my Google days.

Open Policy Agent (OPA) allows plugins to define their own bundle signature verification logic.
Since signature verification can be customized with a plugin, I wrote up a plugin that I'll call `multisig`.
I want to share my own findings that implicate any signature verification plugin that isn’t careful.
I was not able to find any open source OPA plugins that modify bundle signature verification logic at all, so this is largely a vulnerability report against my own code that runs nowhere.
I just found the exercise to be interesting.

## Ensuring the right verifier runs

There is a downgrade attack against the signing envelope OPA has, since the `"plugin"` property of `.signatures.json` is unprotected.
You can remove it and any extra signatures in a bundle to make a naïve verifier (just checks all signatures) trust only classical signatures of a tampered bundle.

Indeed, how could you protect this property if signing verification logic can be overridden?
We can configure `multisig` to require specific bundles to use its plugin logic from the consuming side.
First, I noticed that as of OPA v1.23.3, the `VerificationConfig` does not contain the bundle name to do any comparison within the verification logic itself to enforce that requirement.

What if I added it?
An attacker can provide the same roots and entrypoints and use a different name to get around the requirement.
Okay, `multisig` needs to instead **globally enforce** that any bundle that provides _overlapping_ roots with those of my bundle must be signed and verified as my bundle.
A global enforcement means now my plugin has to be part of bundle activation.

I already have a plugin that overrides plugin activation, though.
Having to change bundle activation is not a composable requirement without also introducing a bundle activation composition plugin that other plugins can interop with or risk incorrect behavior.
I either need `multisig` to be single-purpose for me (the right engineering choice), or to write a generic bundle activation composition plugin (the right hobbyist choice).
I will note aside from the global enforcement, I already needed bundle activation logic to enforce an expected signing plugin per specific bundle, because we can't trust the bundle itself to carry the plugin metadata.
The `"plugin"` property can only be considered a _hint_ for how to not necessarily fail a verification because the signature schema is weird.

## Sidequest: bundle activation plugin composition

Some plugins step on each other, and others co-exist, as any LaTeX writer will be well familiar with.
Let’s say bundle activation composition follows a directed acyclic graph, where constraints on plugin activation logic ordering can be expressed as

* `A` before `B`
* `A` initial: nothing explicitly ordered before it, with an exception list of plugins that may go ahead of it
* `A` terminal: nothing explicitly ordered after it, with an exception list of plugins that may go after it
* `A` strictly first, with an exception list of plugins that may go ahead of it
* `A` strictly last, with an exception list of plugins that may go after it

I will not be solving the global namespace problem of whether my `multisig` is distinct from your `multisig` because remember—naming things is hard, but mostly it's that OPA doesn't require tying a plugin to its canonical implementation source via URL like, say, a Golang module does.
Initiality and terminality are useful for a collection of plugins that interop with each other for special setup and tear down bits, but don’t have any global requirements over other plugins.
I want to ensure that `multisig` is strictly first so that nothing operates on untrusted bundles at activation time, but I'm okay granting exceptions to other plugins that are only doing their own trust verification steps.

Next, given that bundles that should be `multisig` are checked to carry that marker, they will be verified against that.

## Actually verifying multiple signatures

We now have to determine how to establish trust in which keys for a multi-signature setup.
We want to allow for rotation, but whether keys can rotate individually or need to be changed together is another design decision.
You might have multiple stages of advancing a bundle governed by different teams, all of which may use both classical and PQ keys, so now you need to say which keyids must appear together to allow different teams to independently rotate.
Let's have fun and also say that the order matters—for example, say we don’t want “ready to ship” to be a signature that appears before "passed QA".

Order in an array means nothing to an attacker if all the prior content of the array isn't also part of what the next signature signs.
That's not what either the JOSE or COSE signing envelopes do though.
All signatures are of the same sigstruct.
But wait, doesn't that mean both JOSE and COSE internet standards for multiple signatures are also in hot water?
They don't protect against dropping or reordering signatures either.
They can only be used for "here's some ways I've signed this content, in no particular order."
Nuggets.

What is there to do?

## Multiple signatures named as one

All the cleverness of a `multisig` plugin to put constraints on the sequence is also known as a signing algorithm.
We have to name each configuration.
Nonstandard algorithms have to be globally unique, so since I don't have my own PEN for use in an OID like some other cool cats, I'll use `urn:uuid:$(uuidgen)` in `"alg"`.
Each time I add another expected stage for bundle advancement, I need to create a new algorithm identifier and update my stages to know which algorithm to use based on their incoming pre-signed payloads.
Each algorithm identifies the sequence of wrapping that happened before, so to add to any distinct sequence, we need to use distinct identifiers.
Since I'm already defining my own algorithms, I guess I have to have my own codepoint for the specific classical/PQ composite.

At verification time, an algorithm that should be interpreted as a signature of a prior stack of signatures does that layer of verification before peeling back to the next algorithm and dispatching to that verifier.
The keys I present to the verifier will also only have these custom signature algorithm identifiers, and there will only be a single signature, so hold on, I don't need custom bundle activation anymore.
Aw, but I already wrote the topological sort (sad hobbyist voice).
Well anyway, just put `signing:` configuration on all the bundles you expect to be signed, and reference the keyid with a funky algorithm.

## Lessons learned

Listen to Sophie (I learned this years ago, but y'all should listen to Sophie).
The construction I landed on is cumbersome, and necessarily so in order to maintain the guarantees I set out to maintain.
Every new way to interpret a signature is a distinct signing algorithm—don't fool yourself into thinking otherwise, or you will give your signing envelope subtle bugs.

Multiple signatures on an envelope should be for algorithm and key trust transitions (i.e., OR semantics), not composites (i.e., AND semantics).

