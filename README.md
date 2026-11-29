# OEIS A287683: Infinitely many practical-number quintuples

**Submitted to the community repository; awaiting merge.** Status recorded 29 November 2026; [view the live submission](https://github.com/lefttosolve2/open-math-agents/pull/91327).

## The result

There are infinitely many integers n for which n - 6, n - 2, n, n + 2 and n + 6 are all practical numbers.

The construction supplies explicit practical cores, certifies cyclotomic threshold conditions in Lean's kernel, and uses an exponent recurrence to generate infinitely many centers. A practical number is a positive integer whose smaller positive integers can all be expressed as sums of distinct divisors of that number.

## Proof and contribution

[Read the Lean proof](proofs/oeis-a287683.lean) · [Original problem](https://oeis.org/A287683) · [Community submission](https://github.com/lefttosolve2/open-math-agents/pull/91327) · [Research portfolio](https://github.com/cnaugzzz)

Colin Naugle designed and directed the multi-agent research system that produced this submission. GPT-6.2 Astra developed the mathematical construction and Claude Opus 5.5 formalized it in Lean. Claude Fable 5.2 contributed a separate review. The original proof header is preserved.

This is Conjecture 4 in Giuseppe Melfi's 1999 paper, On 5-tuples of twin practical numbers. The proof credits Melfi's reduction (Proposition 1 / Theorem 1, pp. 732–733). See the [pinned formal statement](https://github.com/cnaugzzz/open-math-agents/blob/aa9ed78f5a72dd6aafd34e1e3270125c3f095eb5/statements/oeis-a287683.lean) for the exact definitions and quantifiers.

This repository is a public release snapshot of the submitted proof. The community submission is the maintained contribution record; this copy preserves the exact source revision for inspection and reproduction.

## Verification

The submission reports acceptance by the local community checker, with solution axioms restricted to `propext`, `Classical.choice` and `Quot.sound`. The upstream pull request is still awaiting merge at the status date. Repository merge status and formal checking do not by themselves establish novelty or external mathematical peer review.

See [VERIFY.md](VERIFY.md) for commands to reproduce the check in its pinned environment. The proof uses the community project's generated statement module and is not a standalone Lean project.

## Files and provenance

- [`proofs/oeis-a287683.lean`](proofs/oeis-a287683.lean): unchanged submitted Lean proof.
- [`PROVENANCE.json`](PROVENANCE.json): source commit, Git blob hash and contribution link.
- [`VERIFY.md`](VERIFY.md): pinned reproduction instructions.
- [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE): upstream license and attribution notices.

Source revision: [`aa9ed78f5a72dd6aafd34e1e3270125c3f095eb5`](https://github.com/cnaugzzz/open-math-agents/commit/aa9ed78f5a72dd6aafd34e1e3270125c3f095eb5).

Code and Lean files are distributed under Apache License 2.0. Source problem descriptions and metadata retain their source licenses; see NOTICE and the linked original problem.
