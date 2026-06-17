# Spec Quality, Measured

## Why specification, not model size, is the lever, across 23 coding domains, three model families, a routing economy, and a measured denominator for spec tightness

Author: Dominick Trolian. Related published work: [Spec Quality, Not Model Size](https://github.com/nicky2tymze/spec-quality-not-model-size), [Keys to All the Cars](https://github.com/nicky2tymze/keys-to-all-the-cars), [From Estimated to Measured](https://github.com/nicky2tymze/estimated-to-measured).

---

## Abstract

The standard assumption in AI coding tools is that better models produce better code, and that when a model fails the fix is to upgrade. This account argues the opposite, and measures it. Most coding failures are not capability failures. They are specification failures: the model implements something, but not what the customer meant. A two-input pipeline that separates behavioral specification from naming convention, and resolves the behavioral ambiguity before implementation, recovers a weak model from a 2.7 percent K-sampled customer-only floor to 100 percent across 23 coding domains, including 10 randomly generated challenges it never helped design. The effect reproduces independently at 98.4 percent mean with a generic elicitor, holds across the Claude, GPT, and Gemini families, and turns model selection into a routing decision where the cheapest capable implementer can cost a fraction of a cent. The same structure that closes these gaps can be measured directly: independent builds of an apparently airtight spec diverge in ways prose review never surfaces, and a mutation kill rate puts a sampled denominator under whether an automated probe would have caught those divergences. The thesis is amplification, not democratization: make a developer as good as the spec, and the lever is spec quality, not model size. The components here have prior and concurrent work, mapped in Relation to prior work; the contribution is their integration into one measured system, an independent derivation, and several specific empirical findings. The customer-only floor is K-sampled; pipeline scores are single-run, and Limits states the remaining caveats.

---

## 1. The thesis

When an AI coding tool fails, the reflexive move is to reach for a bigger model. That move assumes the bottleneck is capability. The evidence here is that the bottleneck is usually specification.

A customer description is ambiguous by nature. It leaves edge cases unstated, error behavior unspecified, data-structure choices open, and ordering rules implicit. A model handed that description does four jobs at once: infer what the customer meant, decide what the library is called, handle every case it was not told about, and write working code. The failure modes are independent, and the largest of them have nothing to do with how capable the model is.

The product framing that follows is amplification, not democratization. The goal is not to lower the bar so anyone can ship software. The goal is to make a developer as good as the spec they can write, and then to make the spec carry the answers a careful developer would have asked for. The lever is spec quality. Model size is a secondary dial, and as the routing results below show, often the wrong one to spend on.

---

## 2. The two-input pipeline

The pipeline has two inputs and produces an implementation.

**Input one, the customer description.** Natural language, written as a non-technical customer would describe the feature. Deliberately ambiguous in the ways real requirements are.

**Input two, the naming convention.** Written by the developer: exact class names, method signatures, file structure, package exports. These are the decisions a customer cannot be expected to make and a developer should not have to guess.

The separation is not arbitrary. It mirrors the actual structure of what is unknown at implementation time. Behavioral decisions belong to the customer and are resolved by asking the customer. Naming decisions belong to the developer and are resolved by convention. A process that conflates them, or that asks about one and not the other, has a structural gap that no amount of model capability closes.

Three phases run between the inputs and the code:

**Behavioral elicitation.** An analyst prompt reads the customer description and generates targeted, behavior-only questions: error conditions, boundary behavior, ambiguous outcomes, implicit invariants, type handling. It never asks about class names or implementation choices. Several question categories are mandatory by architecture rather than by what the description happens to mention, so the pipeline asks about input validation, eviction policy, invariants, per-key isolation, and the choice between error, sentinel, and clamp whenever the API has the shape that makes those questions live.

**Oracle answers.** An oracle answers each question with concrete input and output examples. In deployment the oracle is the customer or product owner. In these studies it is a model reading a complete behavioral spec.

**Constraint extraction.** A step that reads the behavioral answers and lifts any answer that overrides a common programming default, heap direction, division truncation, idempotency semantics, into an explicit imperative placed at the top of the implementer prompt. This prevents the implementer from defaulting to a training habit where the spec requires something else. It costs roughly a tenth of a cent and changes behavior measurably.

The implementer then receives the customer description, the behavior question-and-answer document, the naming convention, and the constraint list, and writes the code. The floor baseline is the implementer receiving only the customer description and implementing directly.

---

## 3. Methods

**Models.** The implementer under primary test is Claude Sonnet 4.6 (`claude-sonnet-4-6`). The elicitor, oracle, and probe author are also Sonnet 4.6 unless stated otherwise. Comparison implementers are Claude Opus 4.8, OpenAI GPT-4o, o4-mini, and o3, and Google Gemini 2.5 Flash. Where a result carries forward from a prior run rather than a fresh one, it is marked.

**Domains.** Thirteen lab domains were hand-engineered, each targeting one ambiguity type. For each, four artifacts were written: a customer description with deliberate but natural ambiguities, an oracle spec that fully resolves them, an acceptance-test suite that enforces the resolved behavior, and a naming convention. Ten further domains were generated by a frontier model (description, oracle spec, and acceptance tests) and run with a generic, untuned elicitor across two independent blind batches of five, the second produced with no exposure to the first batch's results. One additional domain, `throttle`, was generated after the harness was finalized and never seen during any tuning.

**Scoring.** A build is scored by running its domain's acceptance-test suite against the generated implementation and taking the pass rate. Floor is the implementer given only the customer description. Pipeline is elicit, oracle, constraint extraction, implement. Unless a run is explicitly multi-seed, each cell is a single generation, which is the dominant source of variance in the floor column.

**Mutants.** A seam-mutant is a build that is correct except for one deliberately wrong interaction seam (for example, LIFO instead of FIFO among equal-priority items, or a stored value aliasing internal state). Mutants are planted by hand into an acceptance-validated reference. The library used for probe-completeness reporting is 25 mutants across 12 domains.

**Probe.** A probe is a Python script, generated by the Sonnet probe author from the naming API and customer description, that exercises the public interface across many cases and prints a dictionary mapping case labels to outcomes. Because every build honors the same naming convention, one probe runs against every build of a domain. Generation follows a 12-class edge-class checklist (normal, boundary, error, idempotency, equal-key collision, duplicates, cascade, simultaneity, reapply-after-change, aliasing, self-reference, rounding tie-break). A probe is complete for a domain iff its trace kills every seam-mutant, where a kill is a trace that differs from the trace against the correct reference. The metric is oracle-free.

**Kill rate.** Probe completeness is sampled, not binary, because each probe is a fresh stochastic generation. The kill rate of a mutant is measured over K independent probe generations, where one generation tests every mutant in its domain.

All dollar figures in this account are single-run measurements at the precision the API logs, and should be read as approximate rather than as seed-averaged estimates. The limits of this design, single-run floors, author-constructed domains and oracles and tests, and a small hand-planted mutant set, are stated in full in Limits.

---

## 4. The core result

Across 23 domains covering 11 distinct ambiguity types, the pipeline recovers Sonnet 4.6 to 100 percent on all 23. The floor it recovers from requires care to state, because it depends sharply on whether the implementer is told the module name, and the decomposition below makes that explicit. The per-domain results:

```
LAB DOMAINS (hand-engineered)                          model: Sonnet 4.6
  domain     weakness                  floor   pipeline    pipe_$
  -------------------------------------------------------------------
  arena      naming                     0.0%     100.0%   $0.0363
  expr       algorithm choice          71.8%     100.0%   $0.0650
  ttt        state machine             13.3%     100.0%   $0.0363
  bank       implicit invariants        0.0%     100.0%   $0.0279
  wrap       boundary conditions        0.0%     100.0%   $0.0212
  cart       accumulation/replace       0.0%     100.0%   $0.0238
  pq         ordering ambiguity        21.1%     100.0%   $0.0230
  rng        boundary precision        84.6%     100.0%   $0.0229
  bus        idempotency               81.2%     100.0%   $0.0242
  pipe       failure semantics         63.2%     100.0%   $0.0238
  lru        implicit invariants       31.2%     100.0%   $0.0239
  serial     type preservation         87.5%     100.0%   $0.0253
  pages      boundary conditions        0.0%     100.0%   $0.0230
RANDOM CHALLENGES, BATCH 1 (Opus-generated, generic elicitor)
  histmgr    state machine             31.8%     100.0%   $0.0284
  linediff   ordering                   0.0%     100.0%   $0.0480
  ratewin    boundary conditions        0.0%     100.0%   $0.0354
  ringbuf    boundary conditions       54.5%     100.0%   $0.0262
  ttlcache   boundary conditions        0.0%     100.0%   $0.0371
RANDOM CHALLENGES, BATCH 2 (independent blind replication)
  expirekv   boundary conditions        4.5%     100.0%   $0.0407
  ringlog    boundary conditions       48.0%     100.0%   $0.0278
  slidewin   boundary conditions        0.0%     100.0%   $0.0405
  txtdiff    ordering                   0.0%     100.0%   $0.0437
  undotrack  state machine              0.0%     100.0%   $0.0356
  -------------------------------------------------------------------
  23 domains   name-resolved floor avg 25.8%   pipeline 100.0% (23/23)
  pipeline cost $0.021 to $0.065, avg $0.032
```

The 11 ambiguity types span naming, algorithm choice, state-machine completeness, implicit invariants, boundary conditions, accumulation versus replacement, ordering, boundary precision, idempotency, failure semantics, and type preservation. The 10 random challenges test whether the pipeline generalizes to domains it never helped design. It does, on both blind batches.

**The floor, stated honestly.** The floor figure requires care, because it depends on one detail: whether the implementer is told the module name. Three tiers, with the customer-only floor K-sampled across all 23 domains at five runs each:

```
  tier                                       quality              what is unresolved
  ------------------------------------------------------------------------------------
  customer description only                  2.7% (K=5, 23 dom)   naming and behavior
  + module name supplied                     25.8%                behavior
  + behavioral elicitation (full pipeline)   100%                 nothing
```

The customer-only floor across all 23 domains is 2.7 percent, and its variance is the naming result made visible. Twenty of the 23 domains import-error to a flat zero on every run, with zero variance, because the model is never told the module name and does not guess it. The variance lives entirely in the three domains where the module name is guessable: `expr` scored 0, 0, 0, 92.3, 0 (sd 36.9), `bus` scored 87.5, 0, 0, 50, 0 (sd 35.7), and `ttt` ranged 13.3 to 16.7. The per-domain figures in the table above were produced by a build harness that passed the implementer an `src/<domain>/` path, which supplies the module name, so they are the middle tier, behavior unresolved and naming resolved, averaging 25.8 percent, not the customer-only floor the methodology defines. This is disclosed rather than smoothed over: the figure previously headlined as 25.8 percent is a name-resolved baseline, the true customer-only floor is 2.7 percent, and the recovery runs from there. The gap between the first two tiers is the naming result of Section 6 measured from the other direction, since supplying nothing but the module name lifts the floor from 2.7 to 25.8 percent, which is how much of the failure was the module name alone.

**The pipeline column, K-sampled.** The pipeline's 100 percent was single-run, so it was K-sampled at ten runs each on the three domains with the highest floor variance, where a tail would be most likely to hide. Two of the three, `bus` and `ttt`, held at a flat 100 percent across all ten runs with zero variance. `expr` averaged 98.2 percent (sd 5.4), nine runs at 100 and one at 82.1. The pipeline result is therefore a near point mass at 100, not an exact one: on the hardest domain it occasionally dips, and that is the honest shape of the headline number.

**Cost-quality crossover.** Raw Opus 4.8 with adaptive thinking and no guidance, against the all-Sonnet pipeline, on seven crossover domains:

```
  domain   weakness              Opus raw   Opus_$    pipeline  pipe_$    outcome
  ----------------------------------------------------------------------------------
  expr     algorithm choice        92.3%   $0.1256    100.0%  $0.0650   pipeline wins both
  ttt      state machine           16.7%   $0.0801    100.0%  $0.0363   pipeline wins both
  bank     implicit invariants     64.0%   $0.0423    100.0%  $0.0279   pipeline wins both
  serial   type preservation        0.0%   $0.0809    100.0%  $0.0253   pipeline wins both
  pq       ordering                89.5%   $0.0704    100.0%  $0.0230   pipeline wins both
  bus      idempotency             81.2%   $0.0286    100.0%  $0.0242   pipeline wins both
  wrap     boundary conditions    100.0%   $0.0146    100.0%  $0.0212   tie, Opus cheaper
```

The pipeline wins on both quality and cost in six of seven. The seventh is an honest tie where a strong model resolves the ambiguity on its own and the pipeline's cost is unnecessary. Two cells are worth stating alone. On `serial`, raw Opus scores 0 percent, defeated by a naming convention it cannot recover without the naming input. On `bus`, raw Opus scores exactly the Sonnet floor, so a more capable model bought nothing; structure was the only lever that moved it.

**Specification symmetry.** A natural objection is that the pipeline received a naming convention raw Opus never saw. That gap was closed by eliciting the naming convention through a question instead of pre-loading it, so both subjects start from the customer description alone. The pipeline still hit 100 percent on all seven crossover domains. The advantage is not from receiving more information. It is from knowing what to ask for.

**Permission to ask.** A second objection is that the model was simply not told it could ask. Raw Opus was given explicit permission to ask up to eight clarifying questions with a live oracle answering. The three-tier summary across the crossover domains:

```
  condition                              avg quality   cost range
  -----------------------------------------------------------------
  floor, Sonnet, no guidance               ~57%        $0.004 to $0.038
  floor, Opus, no guidance                 ~63%        $0.015 to $0.126
  Opus with permission to ask              ~98.7%      $0.033 to $0.098
  pipeline, Sonnet, structured             100.0%      $0.021 to $0.074
```

Permission helped substantially, but Opus still missed on two of seven domains and cost more than the Sonnet pipeline on every domain. A structured, role-separated set of questions is cheaper and more reliable than a capable model asking freely, because the pipeline does not ask because it was instructed to. It asks because elicitation is the architecture.

---

## 5. Independent reproduction

A clean-harness reimplementation, one parameterized runner with a single generic elicitor and no per-domain tuning, reproduces the effect.

```
  set                       at 100%     mean
  ------------------------------------------------
  Lab (13)                  12 / 13     98.3%
  Random + blind (11)       10 / 11     98.5%
  All (24)                  22 / 24     98.4%
  total cost $0.64 across 48 runs, single pass per domain
```

Three things this establishes. The effect reproduces independently rather than living in one bespoke harness. Generalization holds: `throttle`, generated after the harness was finalized, recovered from 0 to 100 percent. And structure beats tuning: a single generic elicitor carried 12 of 13 lab domains to 100 percent, including domains the original runs had tuned per-domain prompts for.

The residuals are honest and located. The pure naming domain settles at 77.4 percent under a generic elicitor, the one place per-domain attention still closes the last gap, because a generic elicitor under-applies the exact constructor signatures the convention specifies. One random domain reads 84.0 percent within single-run variance. A mean of 98.4 percent with explainable dips is the signature of an honestly measured system rather than one tuned to a clean 100.

---

## 6. Cross-family: naming is the other half

Running the same experiment across model families isolates the failure mode the Claude results blurred. Floor accuracy, no guidance, on the seven crossover domains:

```
  model        floor avg
  ------------------------
  Opus 4.8       63.4%
  Sonnet 4.6     39.3%
  o4-mini        49.8%
  o3             45.4%
  Flash          40.2%
  GPT-4o         12.9%
```

These are name-resolved baseline floors in the sense of Section 4, with the module name supplied, which is why they sit above the near-zero customer-only floor. Even so, GPT-4o floors lowest, and the reason is the rest of naming. Five of its seven domains fail outright with an import error: the model wrote code, but the acceptance tests could not import the module it named. Given explicit permission to ask up to eight questions with a live oracle, GPT-4o improves to 42.9 percent, and the failure mode is precise. Its behavioral questions are comprehensive and accurate. It asks about error types, division semantics, associativity, boundary behavior, and return values, and receives correct answers to all of them. On six of seven domains it never asks what the module is called.

A model that asks good behavioral questions, receives correct answers, and still fails is not failing on behavior. It is failing on naming, because from a developer's standpoint naming is a decision the developer makes, not a question the customer answers. That assumption is correct in most software work and wrong wherever the names are already fixed by a test suite, a contract, or a downstream caller. The pipeline scores 100 percent on all seven, because it asks the naming question unconditionally, by architecture, regardless of what the description contains. This is the empirical content of the two-input structure: the behavioral half a capable model approximates when permitted; the naming half it does not.

**External check on HumanEval.** The naming claim was then tested on a benchmark the author did not write, scored by that benchmark's own tests. Across all 164 HumanEval tasks, an implementer given the full behavioral spec but not the contracted function name was compared to one given the name:

```
  condition                            Pass@1    scored by HumanEval's own tests
  ----------------------------------------------------------------------------------
  name supplied                        98.8%     behavior ceiling
  name withheld, model chooses         52.4%     -46.3 pp
  name withheld, fuzzy resolver        93.3%     recovers 40.9 of the 46.3 pp
  model chose the contracted name      54.3% of the time
```

Withholding the contracted name costs 46.3 points. Of that, 40.9 points is pure name-resolution: a fuzzy resolver that accepts any single top-level callable recovers it, because the behavior was correct and only the name differed. Just 5.5 points is genuine behavior loss. This confirms naming as a real, separable failure mode on external tasks and external tests, and it answers the obvious deflation directly. The penalty is overwhelmingly name-matching, which is exactly the claim, because where a name is fixed by an external contract, a test suite, an API signature, a downstream import, the fuzzy resolver does not exist and behaviorally-correct code fails outright. The model guessed the exact contracted name only 54 percent of the time, even though HumanEval names are descriptive, which bounds the claim usefully: naming fails hardest where the contracted name is not derivable from the behavior, which the in-house domains exhibit and HumanEval only partly does.

---

## 7. Routing: the implementer is a variable

Holding the elicitor and oracle fixed on Sonnet and varying only the implementer shows that once the architecture collapses ambiguity, model selection becomes a deployment decision rather than an architectural one. Pipeline accuracy, same Sonnet elicitation, seven domains:

```
  implementer   pipeline avg   floor avg   recovery     impl cost / domain
  --------------------------------------------------------------------------
  Sonnet 4.6      100.0%         39.3%      +60.7 pp     ~$0.006
  o4-mini         100.0%         49.8%      +50.2 pp     $0.006 to $0.011
  Flash (2.5)      99.6%         40.2%      +59.4 pp     $0.0003
  GPT-4o           88.6%         12.9%      +75.7 pp     $0.005 to $0.008
```

The floor avg and recovery columns use the name-resolved baseline of Section 4, with the module name supplied, so each recovery is measured against the middle tier rather than the near-zero customer-only floor. Three of four implementers reach 95 percent and up; two reach 100, including the hardest recursive-algorithm domain (o4-mini). GPT-4o fails only where the task demands recursive algorithm construction its implementation cannot handle. The shared Sonnet pipeline costs about $0.032 per domain; the implementer adds the slot cost above. A companion configuration runs all three slots on Flash at roughly $0.0009 per domain, a 97 percent reduction from the all-Sonnet pipeline, holding near 99 percent.

The routing table the data supports:

```
  task type                                    implementer   quality    impl cost
  --------------------------------------------------------------------------------
  state machine, data structure, serialization  Flash        100.0%     $0.0002 to $0.0003
  recursive algorithm, complex logic            o4-mini      100.0%     $0.006 to $0.011
  everything, maximum reliability               Sonnet       100.0%     ~$0.006
  standard domains, cost-sensitive              GPT-4o       100% on 6/7 $0.005 to $0.008
```

The point that matters for this account is that the result rides on the structure, not the model: the same pipeline recovers four families to near-ceiling, which is only possible if the structure is doing the work. This routing thesis is treated at length in Keys to All the Cars.

---

## 8. The cheap-implementer economy

Two slots, two models, make the economics concrete. An Opus elicitor paired with a Sonnet implementer reaches 100 percent at $0.0759 per task, against a raw Opus interview that reaches 92.3 percent at $0.1256. The structured split is both better and cheaper than the stronger model working alone. The general statement: structure compensates for model weakness, so the spend that buys quality is spend on specification, not on a larger implementer. The implementer is the slot to economize.

---

## 9. The overhead finding: ceremony is not structure

Structure is the lever, but not all structure helps, and this is the sharpest negative result in the program. A scrum-master-style pipeline that wraps implementation in test-driven and agile ceremony, story decomposition, per-story execution, review loops, costs 5 to 6 times more than raw Opus and scores roughly 3 times worse on multi-file integration.

The diagnosis is that test-driven development and agile are human-coordination scaffolding. They exist to synchronize many minds that cannot share state, that forget, that hand off work across time. Applied to a single model with the whole context in front of it, that scaffolding is pure overhead: it fragments a task that did not need fragmenting and spends tokens coordinating a team of one. The structure that helps resolves ambiguity before implementation. The structure that hurts imposes human process on a system that is not a group of humans. The correct pipeline is the minimum one: elicit, resolve, implement, with no ceremony that does not earn its cost in measured quality. This negative result is corroborated by recent work, cited in Relation to prior work.

---

## 10. Measuring tightness directly

The results above measure outcomes: did the build pass the acceptance tests. A separate instrument measures the spec itself, and it answers a question reviewers usually estimate without a denominator.

The usual way to report a review or spec process is a catch rate: bare prompt 20 to 25 percent, comprehensive 70 to 80, multi-model 95 and up. These share one defect: the denominator is unknown. A finding count is a numerator. The real total includes every defect no run found, so a catch rate calibrated against the union of findings is an upper bound, not a measurement. Converting estimated to measured requires injecting defects you can count and measuring what fraction the process kills.

Three different quantities get called a catch rate, and they must be kept distinct. One, review catch-rate against injected spec defects. Two, probe completeness against injected implementation mutants. Three, independent-build divergence as a spec-hole detector: have several models implement the same spec and diff their outputs, where every disagreement is a question the spec failed to answer. This program measures the second and third. It does not yet measure the first.

Divergence is the cheapest detector and a real one. Four independent builds of a spec that read as airtight disagreed 110 ways across a few hundred inputs. Every disagreement was a hole no human or model had spotted by reading. It complements a second reviewer, which shares the first's blind spots, by relying on disagreement rather than agreement. The multiversion-programming literature supplies the necessary caution in the other direction: independently developed versions fail in correlated ways more often than independence would predict (Knight and Leveson, 1986), so agreement across builds is not evidence of correctness. This work treats only disagreement as informative, which is a sound signal of underspecification even where agreement is not a sound signal of correctness.

One worked example threads all three quantities. A spec for an averaging function never stated its rounding tie-break. Round-half-even and round-half-up are both valid readings, so independent builds diverge only on exact-half inputs with an even floor: a mean of 2.5 returns 2 under one and 3 under the other. Prose review never surfaces it. The divergence detector did. The implementation mutant with the rounding mode flipped was killed by the generated probe about 85 percent of the time until the probe generator was instructed to construct the even-floor boundary case, after which it killed at 100 percent.

At scale, a full clean run at K equals 20 across twelve domains and 25 mutants:

```
  result                          kill rate
  ------------------------------------------
  24 of 25 mutants                  1.00
  ledger / round_half_up            0.85   (lifted to 1.00 by adding the rounding edge-class)
  dispatcher / mutation-in-iter     52/52  (measured separately at K=12+40)
```

Probe completeness is a rate, not a binary. A methodology result follows: near-1.0 claims require K of at least 40, because a single K of 20 is itself noisy enough to misattribute a genuine 0.97 mutant as a clean 1.00 or a false regression.

The taxonomy of where specs leak is small and enumerable. The two layers:

```
  STRUCTURAL PRIMITIVES (the pieces)              15, each with an isolating domain at 100%
    accumulator, key-value map, append-only log, bounded buffer with eviction,
    priority collection, state machine, undo/redo history, partition, sequence diff,
    recursive-descent parse, encode/decode bijection, interval predicate,
    sliding-window counter, fold, tally
  INTERACTION PRIMITIVES (the seams, where closure stops being free)              13
    input validation, boundary/overflow, eviction policy, time/expiry,
    implicit invariant/atomicity, per-key isolation, error vs sentinel vs clamp,
    round-trip type fidelity, tie-breaking, simultaneous-event ordering,
    cascade discipline, mutation during iteration, branch truncation
```

Twenty-eight entries, each with a stated closing rule, sits in the same numeric range as the common 30-to-50 estimate, but the comparison should not be oversold: that estimate counts spec-defect mutations to inject, and these 28 count construction primitives, which are different taxonomies at different granularities. The honest claim is that the count of distinct gap-kinds is small and writeable down, not that the set is proven closed. The interaction layer manufactures new ambiguity at the seam, which makes it a second generative layer rather than a set the structural primitives close over, and whether the 13 interaction entries are themselves closed under composition is open.

Each seam closes through one of two channels: a mandatory question that forces the spec to carry the answer, guarded by a structural trigger so it fires only on the right shape, or a numbered probe edge-class that forces the generated test to build the separating case. The honest status of the interaction layer has three confidence tiers, not one. One seam is genuinely open, tie-breaking and order-among-equals, which is opaque and divergent and closes by injecting the exact procedure rather than by asking. Five seams are named as mandatory questions and verified to fire on the right domains, but verified-to-fire is not yet measured-to-rescue. Twelve probe edge-classes were grown by falsification and are exactly as strong as the domains that probed them, and the one mutation-during-iteration case killed 52 of 52 closes one mutant rather than the whole class. These three tiers should not be flattened into a single number.

This instrument is previewed in full as From Estimated to Measured.

---

## 11. Relation to prior work

The components of this account are not first of their kind, and an honest reading requires saying where each sits. Several of these connections were found after the fact. The program was built from first principles without the literature in hand, and the independent convergence is itself part of what it shows, but convergence is not precedence.

Mutation testing is the origin of the kill-rate-as-completeness idea (DeMillo, Lipton, and Sayward, 1978; surveyed by Jia and Harman, 2011), and it has already been applied to measuring the completeness of model-generated specifications, where a completeness rate counts the fraction of injected mutants a specification detects (arXiv 2503.04779). The probe-completeness metric here is the same machinery applied to an auto-generated behavior probe rather than to a written specification.

Detecting ambiguity by checking consistency across independent generations, and then asking targeted clarifying questions, is the core of ClarifyGPT (Mu et al., FSE 2024; arXiv 2310.10996), which performs a code-consistency check and, when generations disagree, prompts for clarification. The behavioral-elicitation half of this pipeline occupies the same ground. What differs here is the architectural separation of naming convention from behavioral specification as two distinct inputs, and the empirical finding that the half a capable model reliably misses is naming.

Using disagreement across independently produced outputs as a signal of underspecification is established in recent work on cross-model disagreement for uncertainty quantification, where a large share of disagreement traces to task underspecification. Differential testing of multiple implementations against one specification is long-standing and has recently been applied with language models (DiffSpec, Rao et al., 2024; arXiv 2410.04249), though that line generates tests to expose differences between known implementations rather than treating divergence between independent builds as a spec-hole detector. The multiversion-programming literature also supplies the caution stated above (Knight and Leveson, 1986).

Routing work to the cheapest capable model is the subject of a large cascade-and-routing literature (FrugalGPT, Chen et al. 2023, arXiv 2305.05176, and its successors). Repairing ambiguous requirements against input-output examples has direct analogues (SpecFix, arXiv 2505.07270, and related 2025 work). The negative result on ceremony is corroborated rather than novel: recent evaluations of classical software-process models as coordination mechanisms for model-based code generation (arXiv 2509.13942), and broad studies of multi-agent coordination overhead, report the same degradation on tasks that admit compact, self-contained solutions.

What this account contributes against that background is the integration of these pieces into one measured pipeline, an independent derivation of them, and specific empirical findings. The two-input separation itself is not offered as novel practice, since implementing against a fixed interface is routine. What is offered is the measured finding that capable models, given permission to ask, reliably elicit the behavioral half and reliably omit the naming half, which is what makes the separation load-bearing rather than incidental.

---

## 12. External validation

The single-author closed loop is the structural limit named throughout: tasks, oracle, tests, and elicitor share an author, so an in-house 100 percent is partly circular. Two experiments address it directly, on benchmarks the author did not write, scored by those benchmarks' own tests.

The naming claim was tested on HumanEval (Section 6): withholding the contracted function name costs 46.3 points across all 164 tasks, of which 40.9 is pure name-resolution, scored by HumanEval's own tests.

The recovery claim was tested on MBPP-sanitized. To create floor headroom, the implementer was a deliberately weak model (Haiku) and the pipeline supplied the structure, a Sonnet elicitor and a Sonnet oracle reading MBPP's reference solution. Both arms received the contracted function name, so the isolated variable is behavioral resolution, not naming. The implementer never saw the reference or the tests, and MBPP's own test list scored both arms.

```
  arm                              Pass@1   scored by MBPP's own tests, N=100
  --------------------------------------------------------------------------------
  floor (weak implementer alone)   78.0%
  pipeline (elicit + oracle)       94.0%    +16.0 pp
```

The lift is 16 points, with a 95 percent confidence interval of plus 8.3 to plus 23.7 and a McNemar exact two-sided p of 0.0001: the pipeline rescued 17 of the 22 tasks the weak implementer failed and broke only one. The effect is the same order of magnitude as the lift ClarifyGPT reports on this benchmark, roughly 10 points for GPT-4, but that is not an apples-to-apples comparison and should not be read as one: the implementer here is Haiku, chosen specifically to create floor headroom, and the setups differ. What the result establishes is narrower and real: on tasks and tests the author did not write, the structure lifts a weak model by a statistically robust margin. It does not close the human-oracle gap, since the oracle here reads MBPP's reference solution rather than a human. The confound is reduced, not escaped: the tasks and the scoring are external, the oracle is not yet.

---

## 13. Limits

Floor scores are single-run and noisy: the same domain has scored 0 and 95 percent on separate runs, and 71.8 and 94.9 percent on others. Pipeline scores show far less variance, but single runs bound every claim that rests on them. The oracle in these studies is a model reading a machine-written spec, not a human; human-oracle validation is the most important open question. The domains are small, single-function or small-module exercises with author-written oracles and author-written acceptance tests, and the random challenges, though never seen during design, were generated by a frontier model and so sit near the same distribution as the oracle. The whole loop, domains, oracles, tests, elicitor, and scoring, is authored by one party, which is the structural weakness behind every number; an adversarial external defect set and a second pair of hands are the most valuable next step. Section 12 reports a first external check against this: on MBPP-sanitized, scored by MBPP's own tests, the structure lifts a weak implementer by 16 points, which begins to answer the confound without closing it, since the oracle there still reads a reference rather than a human. The in-house 100 percent figures should still be read as facts about this sandbox; the external lift is the evidence that the mechanism carries beyond it.

The tightness instrument measures probe completeness and build divergence, not review catch-rate against injected spec defects, which is a different instrument on a different denominator. There is also a denominator problem one level down: a kill rate of 24 of 25 says the probe is good at the mutants that were written, not that the mutant set covers the space of injectable defects. The kill rate has a denominator; the mutant set does not. The bridge between the three quantities is currently threaded through one worked example and needs to hold across many holes before it is more than suggestive. Completeness is asymptotic: every surviving mutant names a missing class, so the basis is driveable but never stamped done. The seam rules are verified to fire; whether forcing the question rescues a build a weaker model would lose is a separate measurement not yet run.

Two numbers in this account can look contradictory and are not. A build can pass its acceptance suite at 100 percent while a probe misses a mutant some fraction of the time, because they are different instruments: the acceptance suite is hand-written and fixed, the probe is auto-generated and stochastic. A surviving mutant is evidence that no single oracle, including the hand-written acceptance suite, is guaranteed complete, which is the reason the probe-completeness instrument exists at all. The 100 percent acceptance figures should therefore be read as 100 percent against a specific hand-written suite, not as proof of behavioral correctness.

---

## 14. What it adds up to

The bottleneck in AI coding is specification, not capability. A two-input pipeline that separates behavioral specification from naming convention and resolves the behavior before implementation recovers a weak model to 100 percent across 23 domains, reproduces independently at 98.4 percent, holds across three model families, and turns the implementer into a cheap, routable variable. Ceremony borrowed from human team coordination subtracts from this rather than adding to it; the structure that helps is the minimum structure that resolves ambiguity. And the spec itself is measurable: independent-build divergence detects the holes, a sampled mutation kill rate measures whether a generated probe would catch their consequences, and the taxonomy of where specs leak is small enough to write down with a closing rule for each kind.

None of these components is first of its kind, and the honest map is in Relation to prior work. What this account contributes is their integration into one measured pipeline, an independent derivation that reached them without the literature in hand, and specific empirical findings: the decomposition of the failure into a behavioral half a capable model supplies and a naming half it does not, the corroboration that human-process ceremony subtracts value on a single model, and the methodological point that probe-completeness claims need K of at least 40.

The product statement is amplification, not democratization. Make the spec carry the answers a careful developer would have asked for, and a developer, or a cheap model, becomes as good as the spec. Spec quality is the lever. Model size is not.
