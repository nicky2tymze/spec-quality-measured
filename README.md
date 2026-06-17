# The Bottleneck Isn't the Model. It's the Spec.

## Why AI coding tools fail on vague instructions, not weak models, and what actually fixes it

A plain-language companion to the [full technical paper](technical.md). Related work: [Spec Quality, Not Model Size](https://github.com/nicky2tymze/spec-quality-not-model-size), [Keys to All the Cars](https://github.com/nicky2tymze/keys-to-all-the-cars), [From Estimated to Measured](https://github.com/nicky2tymze/estimated-to-measured).

---

## The problem everyone misreads

When an AI coding tool produces the wrong thing, the usual reaction is to blame the model and reach for a bigger one. That instinct is mostly wrong. The AI did not fail because it lacked the brains to write the code. It failed because the instructions it was given were vague, and it guessed.

A customer asks for a feature in plain words. Those words leave a hundred small things unsaid: what happens at the edges, what counts as an error, how ties are broken, what the pieces are called. A human developer, handed the same vague request, asks questions before they start. The AI does not. It fills the gaps with its best guess and ships whatever that produces. Most of the failures that look like the model being dumb are really the model guessing about something nobody told it.

If that is true, then the fix is not a bigger model. The fix is a better spec.

---

## The simple idea

There are two completely different kinds of unknown buried in any feature request, and they belong to two different people.

The first is behavior: what should this actually do. That belongs to the customer. Only they know whether a tie should round up or down, whether an empty input is an error or a blank result.

The second is naming: what should the pieces be called, what is the exact shape of the interface. That belongs to the developer. The customer has no opinion on whether a function is called save or write.

The approach here keeps these two apart and resolves them separately. It asks the customer behavior questions and never bothers them about names. It takes the naming from the developer and never asks the customer to guess it. Then it hands the AI a request that has had its vagueness removed, and lets it write the code. That is the whole idea: make the spec carry the answers a careful developer would have asked for, before the AI starts.

---

## What happened

A weak, cheap model, given only the vague customer request, scored close to zero on a set of coding problems. Given the same request run through this structure, it scored 100 percent. Across two dozen problems, the same recovery held.

It gets more pointed. The structured cheap model was put head to head with a top-of-the-line expensive model working on its own. The cheap structured pipeline won on both quality and cost on six of seven problems. On one problem the expensive model, working alone, scored zero, beaten by something as simple as not knowing what the code was supposed to be called. A more expensive brain did not help. Structure was the only thing that moved it.

And because the structure does the heavy lifting, the model doing the actual coding becomes a swappable, cheap part. One very cheap model, slotted in as the coder behind the structure, hit 99.6 percent at three hundredths of a cent per task. You build the structure once. After that, you route the work to whatever model is cheapest and good enough.

---

## The surprising part: machines are good at behavior and bad at names

When you watch a capable model work, a clean split appears. Give it permission to ask questions about a vague request and it asks excellent ones. It asks about errors, edge cases, what to return, how to handle odd inputs. It gets those answers and uses them well. But it almost never asks what the thing should be called. From its point of view, naming is the developer's job, something it just decides for itself.

That assumption is correct in most of software. It is wrong the moment the name is fixed by something outside the model: a test suite that calls a specific function, an interface another team already built against, a database table that already has a name. There, the model writes perfectly correct code and gives it the wrong name, and the whole thing fails to connect.

This was tested on an outside benchmark, graded by tests written by other people, not by us. A model given the full description of a task but not the exact required name failed far more often than one given the name. Its code was right. It just called things by a different name than the contract demanded. Where a name is fixed by an outside contract, correct code with the wrong name is a total failure, and that turns out to be a large and overlooked source of what looks like AI getting code wrong.

---

## Measuring something everyone only estimates

There is a deeper habit worth fixing. People report how good a code review or a spec process is with numbers like "catches 80 percent of the problems." But nobody actually knows the total number of problems, so that 80 percent is a guess dressed as a measurement. You are counting what you found without knowing what you missed.

You can do better. Plant a known set of mistakes yourself, then measure what fraction your process catches. Now the denominator is real, because you put it there. A second, cheaper trick: have several independent AIs build the same spec and compare their work. Everywhere they disagree is a place the spec was vague, because a clear spec would have produced the same behavior from all of them. Their disagreement is a map of the holes.

One example threads it all together. A spec for an averaging function never said how to round a tie. Two reasonable readings exist, and they only differ on a few exact inputs. Reading the spec would never catch it. But independent builds disagreed exactly there, and once the gap was named, it was closed. The vagueness was invisible to a careful reader and obvious to the measurement.

---

## We checked our own work, hard

The most important part of this is not a result. It is the checking.

The headline recovery number first looked even better than it should have, and the reason was an embarrassing one: the test harness was quietly handing the AI the name of the module, which is exactly the naming help the experiment was supposed to withhold. Caught, the honest floor dropped from a flattering number to nearly zero. That made the recovery look bigger, not smaller, but the point is that the bug was found and named rather than buried. A number that flatters you is the first place to look for a mistake.

Then the whole thing was tested outside its own sandbox. The deepest weakness of work like this is that one person wrote the problems, the answer key, and the grader, so a perfect score can be partly circular. To break that, the method was run on outside benchmarks, with problems and graders written by other people. On one of them, a weak cheap model graded by tests we did not write jumped from 78 percent to 94 percent when given the structure, a gap solid enough to survive a proper statistical test. That does not fully escape the problem, because the answer key was still machine-read rather than resolved by a live human, and that last step is honestly flagged as unfinished. But it moves the result out of the sandbox and into the open.

---

## What it actually means

The slogan is amplification, not democratization. The goal is not to lower the bar so anyone can ship software with no skill. The goal is to make a developer, or a cheap model, exactly as good as the spec they are handed, and then to make the spec carry the answers a careful person would have asked for.

If that is right, a lot of money currently spent on bigger models is spent on the wrong thing. The lever is the quality of the specification, not the size of the model. Buy a tighter spec, not a bigger brain.

There is one more finding worth stating because it cuts against fashion. A version of this that wrapped the AI in the full ceremony of human software process, the stand-ups, the story tickets, the hand-offs, cost five to six times more and produced worse results. That ceremony exists to coordinate many humans who cannot share a memory. Pointed at a single AI that holds the whole problem in view at once, it is pure overhead. The structure that helps removes vagueness before the work. The structure that hurts imposes human bureaucracy on something that is not a group of humans.

---

## What this is not

None of the core ideas here is brand new, and saying so plainly matters more than claiming otherwise. Measuring a process by planting known mistakes, asking clarifying questions when independent builds disagree, routing work to cheaper models, all of these exist in the research literature, some of it recent. This work arrived at them largely from scratch, without that literature in hand, which is worth noting honestly rather than dressing up as discovery. What is genuinely added is the integration of these pieces into one measured system, and one sharp empirical finding: that capable models reliably handle the behavior half of a spec and reliably skip the naming half.

And the honest open question remains the hardest one. In all of this, the person resolving the ambiguity was a stand-in, a model reading an answer key, not a real customer. Whether the same recovery holds when a live human is the one answering the questions is the most important thing left to test, and it is not done. The work is far enough along to be worth sharing and honest enough to say where it stops.

The bottleneck is the spec, not the model. That is the whole claim, and it is now measured rather than asserted.
