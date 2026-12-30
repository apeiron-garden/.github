![Apeiron Garden — Cultivating the infinite.](https://raw.githubusercontent.com/apeiron-garden/.github/main/profile/banner.svg)

## What can a mind discover about its own limits?

Imagine a forager that remembers only the width of a passing shadow. One day, a narrow shadow means safety. The next, a shadow just as narrow means danger.

We can tell the forager to watch which way the shadow moves. **Could it discover for itself that it has been forgetting the wrong thing?**

At Apeiron Garden, we study questions like this in small artificial worlds. We give observers limited information, change one rule, and ask what they can learn from the consequences.

We also keep a record of how our questions change. A failed explanation can be the best clue we leave for the next investigator.

## What we are growing

We grow three distinct, zero-dependency Rust learners independently—each representing a different way of knowing—and one coordination layer that joins them without merging their roots:

- **[Spore](https://github.com/apeiron-garden/spore)** — *Ultra-compact discrete micro-models.* Evaluates sub-kilobyte to sub-10 KB specialists behind one deterministic `MicroClassifier` port with exact parameter-byte accounting and margin abstention. Today: `QuantizedLinear` and `ModularCodebook` evaluators. Next: direct-in-discrete-space trainers, static decision trees and bitwise LUTs, sub-10 KB command-output salience benchmarks, standalone compression Pareto studies, and automated feature-transform + head synthesis.
- **[Seedling](https://github.com/apeiron-garden/seedling)** — *Symbolic relational rule induction.* Independently implements a bounded subset of Popper's learning from failures in pure standard-library Rust, supporting multi-clause recursion, predicate invention, guards, arithmetic, uncertainty ranking, and guided search (~14 MiB median peak RSS vs. ~133 MiB for pinned Popper in recorded stress comparisons). Next: serve as the inspectable relational reasoning engine in multi-learner loops and export fact-free rule libraries to discrete and neural learners.
- **[Rhizome](https://github.com/apeiron-garden/rhizome)** — *Compact offline neural sequence learner.* Trains and runs small character and token GPT models from scratch in pure standard-library Rust with scalar, matrix, and eight-lane auto-vectorized backends, tape-free bounded inference, adaptive validation-selected training, reusable token `engine`, and a local Unix scoring service. Next: act as the continuous associative intuition and unstructured fallback learner whose sequence preferences can be distilled into sub-2 KB Spore reflexes.
- **[Graft](https://github.com/apeiron-garden/graft)** — *Cooperation layer across independent learners.* Today: zero-dependency candidate ordering plus an optional integration crate wiring Rhizome prefix scoring into Seedling search, with recorded structural transfer baselines and their bottlenecks (`161 µs` neural search overhead and misleading-history abstention gaps). Next: abstention-aware guidance with deterministic baseline fallback, sub-2 KB Spore-distilled guides for Seedling, honest equal-wall-clock transfer and three-way perception-to-logic benchmarks, and eventually a closed soft-to-hard wake-sleep loop across all three learners.

Every core crate stays offline, deterministic, and dependency-free. Every performance, generalization, or cooperation claim is tested against simple baselines with reproducible benchmarks—and negative or inconclusive outcomes are recorded alongside wins.

---

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
