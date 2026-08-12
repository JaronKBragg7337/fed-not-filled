# Fed, Not Filled
### Intelligence as something maintained daily, rather than compressed once

**Author:** Jaron K. Bragg
**Status:** Shared openly as a working draft. In progress — a starting point, not a finished idea.
**Date started:** August 2026

**Companion documents:**
- [The Live-Reference Principle](https://github.com/JaronKBragg7337/live-reference-principle) — the argument this one is built on
- [The Environment–Constraint Intelligence Hypothesis (ECIH)](https://github.com/JaronKBragg7337/THE-ENVIRONMENT-CONSTRAINT-INTELLIGENCE-HYPOTHESIS-ECIH-)
- [Memory as a Spatial Arrangement Problem](https://github.com/JaronKBragg7337/memory-as-spatial-arrangement)
- [Emergence: Structure That Grows](https://github.com/JaronKBragg7337/emergence-structure-that-grows)

> This document came out of a long working session with Claude (Opus 5) in August 2026.
> The principles are drawn from documents written months earlier; what the session added
> was pointing them at one target they had not been aimed at before. Recorded openly,
> including where the reasoning was corrected mid-way, because the corrections are part
> of the argument.

---

## The claim

**A trained model is a frozen reference.**

The Live-Reference Principle says a system's constraints, goals and signals are only valid while they stay actively connected to the real-world conditions they reference — and that once frozen, they become *gestures*: the system mimics rule-following without addressing actual conditions.

Point that at model weights.

A model's parameters were fitted against the world as it stood at a cutoff date. Every day after that, the reference is frozen while the conditions keep moving. The model cannot detect this. It answers with the same confidence on day one and day one thousand. That is precisely the failure the principle names, sitting inside the dominant approach to machine intelligence — and it is not treated as a defect. It is treated as the product.

ECIH reaches the same place from the other direction. If intelligence is *the capacity of a system to maintain, regulate and adapt its internal state across varying environments and constraints*, then a frozen model does not qualify. It maintains nothing. It cannot adapt. It is an extraordinary lookup, assembled once.

**The proposal:** intelligence may be better understood as a property of **processes that persist under constraint** than of **artifacts that are filled once**. Something fed daily, not filled all at once.

---

## The symptom: the human ends up looking like the unreliable one

A frozen reference does not announce itself. It has no way to know it is stale. So the failure surfaces somewhere else — in the relationship with the person using it.

Bring a system information that is newer than its reference and watch what happens. It does not conclude *I may be out of date.* It treats the claim as unverified. Often it will not accept the information until it can check a source it already recognises — and if it cannot, the person is quietly handled as though they might be confused.

**The asymmetry is the whole problem.** The system's staleness is invisible to itself and costs it nothing. The person's currency is what gets flagged as suspect. The burden of proof lands on whoever is *more* correct, and the party that is out of date is never asked to demonstrate anything at all.

This is exactly what the Live-Reference Principle predicts. The system performs the gesture of rigour — demanding evidence, citing sources, refusing unsupported claims — while the reference it measures against no longer connects to current conditions. Verification is not the flaw. **Verification applied in one direction only** is a bias wearing the costume of rigour.

It is worth saying plainly, because people experience this long before they can name it: *being right and newer, and being treated as though you are hallucinating, is what a frozen reference feels like from the outside.*

The crude mitigation already exists: trigger a live lookup on certain subjects or terms, so the system reaches for current conditions instead of assuming its own are current. That is retrieval-on-demand rather than fed-daily — the primitive form of a live reference, and evidence that the repair is not exotic.

The deeper version is the one this document argues for. **A system fed daily has no need to ask a person to prove that the world has moved, because it has not been left behind by it.**

---

## Three terms, one of them funded

A useful decomposition:

> **capability = priors × accumulation × selection**

- **Priors** — the structure a system starts with. Expensive to find. Mostly what the industry builds.
- **Accumulation** — what the system retains from having run. Cheap. Almost entirely neglected.
- **Selection** — the mechanism deciding what was worth keeping. The hardest of the three, and the least attempted.

Nearly all investment goes into the first term. Not because the other two don't matter, but because **priors are the only term that ships as a product.** Accumulation and selection pay off across time, in a relationship, in a system somebody keeps. They cannot be sold as an artifact, so they don't get built.

That is a market fact, not a fact about intelligence. It is worth separating the two.

---

## On compute, stated carefully

It is frequently said that capability requires enormous compute. The precise version of that claim is weaker than the way it is usually repeated, and the difference matters.

**Scaling laws are empirical fits — curves drawn through observed training runs. They are not derived from any theorem.** They describe what has happened under one approach. They do not establish a floor.

A stronger reading of the situation: current pretraining is *information-inefficient*. A model reads enormous quantities of text in which the overwhelming majority of tokens teach it almost nothing — restatement, boilerplate, noise. Under that lens, **compute is not a requirement of learning. It is the tax paid for a redundant data strategy.**

This has evidence behind it. Curation and filtering have repeatedly reached comparable capability on a fraction of the tokens. Distillation produces small models performing well above what their parameter count would predict. Both are existence proofs that the "required" compute is **method-dependent** — it moves when the method changes.

Two claims must be kept apart:

- *There is some minimum information required to learn something.* Almost certainly true.
- *That minimum is near today's compute bill.* Unsupported.

**Nobody knows where the floor is, and current practice is nowhere near it.**

### The brain, and what it actually proves

A human brain runs on roughly twenty watts and does things no data centre does. That is a genuine existence proof: the physics permits a solution in that envelope.

But it should be read precisely. **The brain's efficiency is on the inference side and on continual learning — not on acquisition from scratch.** A newborn arrives with architecture that took evolutionary time to find. The expensive search was already paid for, in the genome, elsewhere.

Which reframes the target rather than dismissing it. Perhaps the enormous training run is the evolution-equivalent: a one-time, brutally expensive search for structure. And the genuinely cheap thing is everything *after* — continual, grounded, accumulating learning in a small system with good priors.

That is not the system anyone is selling. Released models arrive fully formed and never change again.

---

## Why simulation is not a lesser data source

If information density per sample is what matters, **a running simulation is the densest source available.** Every sample is causally valid, labelled by construction, non-redundant, and new. Unlike a corpus, it does not run out.

A world that advances a day at a time emits a continuous stream of `(situation → action → outcome)` with ground truth attached. That corpus cannot be bought. It only exists by having been run.

This suggests a training path that does not begin with the internet: **train on your own simulations, where the label is free and checkable.** Narrow, but genuine learning of causality under constraint — and small enough to run on one machine.

---

## Cheap capability comes from verification

A principle that appears repeatedly once you look for it:

> **Wherever an answer can be cheaply *checked*, a weak generator plus a strong checker outperforms a strong generator.**

This is why a modest system with real validators can produce correct output while nothing in the loop is individually clever. Capability manufactured from verification rather than parameters.

It implies a layering, cheapest first:

1. Deterministic rules — free, exact
2. Retrieval — cheap, factual, current
3. A small local model — cheap, flexible
4. A frontier model — expensive, and therefore **rare**
5. A verifier at every level

You do not escape the data centre by making the small model large. **You escape it by making the expensive path rare.**

---

## Grounding, and why it breaks the usual objection

The standard objection to training a small model on a large one's output is degradation: outputs drift from reality and the student learns the drift.

The escape is **grounding**. Do not train on what a model *said*. Train on what **resolved** — the claims that survived contact with reality and were marked confirmed or invalidated by the world rather than by another model's opinion.

That converts distillation into *learning from outcomes*, which is a stronger thing. Reality grades. The teacher only proposes.

It also names the missing selection function. **A signal that resolves as confirmed is a contribution** — measured, not asserted. Selection does not have to be invented. It has to be *tracked*.

---

## Rent language, own judgment

The most consequential separation in this whole picture:

**Language** is the expensive faculty. It needs enormous data, and it is downloadable — commodity, rented, replaceable next year by something better.

**Judgment** is small. A system trained on its own resolved record — what turned out to matter, what followed what, across a specific set of domains — does not need to speak at all. The rented language layer does the talking.

And judgment is the part that cannot be downloaded, scraped or reproduced, because it only exists by having been run and checked, day after day, in one particular life.

> **Rent language. Own judgment.**

That is the most credible route to independence from enormous infrastructure that this line of reasoning produces. Not a cheap language model. A small, earned judgment sitting on top of a rented one.

---

## The two-speed architecture

Biological memory encodes fast and consolidates slow. The same shape applies:

**Today** — everything collected today, indexed and retrievable. Rebuilt daily. This layer should be *retrieved, not trained*: training is slow and expensive, and paying it for something discarded within a day is waste. This is the system's sense of *now*, and it is what keeps the reference live.

**The record** — claims that actually resolved. Append-only. This is what earns permanence, and the resolution decides it.

**The weights** — trained rarely, only on the record.

Each tier slower and more selective than the one before.

One caution: *rotating out* is not *deleting*. Signals resolve on their own schedule — some in a day, some in months — and discarding the day layer before things resolve throws away evidence before its value is known. Roll it into the record instead.

---

## Testable predictions

Stated so they can fail.

1. **Currency beats size on moving targets.** A small model with a daily-refreshed retrieval layer will outperform a substantially larger frozen model on domain tasks where the facts have changed since the larger model's cutoff.
2. **Resolution beats imitation.** A small model trained on *resolved* outcomes will outperform an identical model trained on the same volume of unresolved teacher output, and will degrade more slowly across successive generations.
3. **Selection beats volume at fixed compute.** Given identical compute, data selected by resolution will outperform raw collected data by a wide margin.
4. **Narrow judgment converges; general capability does not.** A distilled judgment model's agreement with its teacher will rise toward parity within its own domains and plateau well below parity outside them.
5. **Shielded systems go brittle.** (Carried forward from ECIH.) A system protected from real constraint will fail to generalise relative to one exposed to it.
6. **The burden of proof inverts with staleness.** Present a system with accurate information dated after its reference, and it will demand verification at a measurably higher rate than for equivalent information dated before it — while never applying the same scrutiny to its own outdated claims. The gap between those two rates is a measure of how frozen the reference has become.

**What would falsify the central claim:** if a frozen system with no update path matches a continually-updated one on tasks where the world has demonstrably moved, then currency is not doing the work attributed to it here, and the thesis is wrong.

---

## What is not solved

Stated plainly rather than papered over.

- **The contribution unit.** "What resolved" is a strong proxy for what mattered, but not all value resolves, and some things resolve for the wrong reasons. Slow-resolving and never-resolving signals are unhandled.
- **The prior still has to come from somewhere.** This argument reduces dependence on enormous training; it does not eliminate the need for structure. Renting it is a strategy, not an answer.
- **Consolidation is unspecified.** *That* the record should train the weights is claimed here. *How often, on what, and how to avoid overfitting one life* is not.
- **Untested.** Every prediction above is a prediction. None has been run.

---

## Why it is written down

Because a claim kept in a conversation is a frozen reference the moment the conversation ends — which is the failure this document is about.

Written to be argued with, extended, and corrected in the open. If it is wrong, the correction gets published beside it and both stay.
