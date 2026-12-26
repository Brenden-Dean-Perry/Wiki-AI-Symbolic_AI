[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Strengths and Limits of Neuro-Symbolic AI](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md) | [Next: Related Methods →](10-Related-Methods.md)

# Modern Systems

> **In brief:** Many current systems pair a language model with something exact, such as a solver, a proof checker, or a program runner. The model supplies ideas, and the exact part supplies certainty. What remains uncertain is whether the formal question matches the one that you meant.

Many current neuro-symbolic systems pair a large language model with something exact: a solver, a proof checker, or a program runner. The LLM brings broad knowledge and flexible language. The symbolic part brings certainty.

Most of them are the [design patterns](06-Neuro-Symbolic-Design-Patterns.md#four-patterns-to-design-with) from page 6 in new clothes, and each section names its pattern. This area moves quickly. The *designs* below should outlast the specific results, which were current as of December 2026.

## Language model as translator, solver as reasoner

*Pattern A: the network reads, and symbols reason.*

```mermaid
flowchart LR
    Q[Question in<br/>plain language] --> L[LLM translates]
    L --> F[Formal statement]
    F --> S[Symbolic solver]
    S -->|answer| A[Result]
    S -->|syntax or solver error| L
```

The LLM never does the logic. It writes the problem in a formal language, and a solver works it out. If the solver rejects the input, the error message goes back to the LLM for another try.

[Logic-LM](https://arxiv.org/pdf/2305.12295) is a clear early example. Averaged over five logical reasoning datasets, the authors reported gains of 39.2% over prompting the model directly, and 18.4% over chain-of-thought. Those numbers come from 2023 models. Newer ones reason much better unaided, so expect a different gap today.

Here is the solver's half, using Z3. The function `follows` tries to make the rules true *and* the claim false. If that is impossible, the claim is proved. In a real system an LLM would write the `rules`; here they are written by hand.

```python
from z3 import Bools, Implies, And, Not, Solver, unsat

contractor, badge, escort, lab = Bools("contractor badge escort lab")

# "Contractors never have badges. Entering the lab requires a badge or an escort."
rules = [
    Implies(contractor, Not(badge)),
    Implies(And(lab, Not(badge)), escort),
]

def follows(premises, claim):
    """A claim follows when the premises plus its negation are contradictory."""
    solver = Solver()
    solver.add(*premises, Not(claim))
    if solver.check() == unsat:
        return "follows"
    return f"does not follow; counterexample: {solver.model()}"

print(follows(rules + [contractor, lab], escort))
print(follows(rules + [contractor], escort))

# follows
# does not follow; counterexample: [lab = False,
#  escort = False,
#  contractor = True,
#  badge = False]
```

This is [proof by contradiction](03-Solvers-Search-and-Planning.md#can-it-be-true-at-all-sat-and-smt-solvers) at work. The second answer is as valuable as the first: the solver not only says no, it describes a situation that proves it (a contractor who is not in the lab needs no escort).

## Neural guidance inside a formal system

### AlphaGeometry: intuition for the one creative step

*Pattern C: the network guides, and symbols search.*

Many geometry proofs need an **auxiliary construction**, an extra point or line that is not in the problem. After that, the rest is routine deduction. There are infinitely many things one could draw, so blind search fails.

[AlphaGeometry](https://www.nature.com/articles/s41586-023-06747-5.pdf) splits the work accordingly:

1. A symbolic engine derives everything it can from the diagram.
2. If the goal is not reached, a language model suggests one construction.
3. The engine tries again with the new point, and the loop repeats.

It solved 25 of 30 olympiad problems, where the best previous method solved 10. The training is as instructive as the result. No human proofs were used. The symbolic engine generated its own examples from random diagrams, so **the symbolic part also served as the teacher**.

### AlphaProof: learning from a perfect judge

*Patterns B and C: the network proposes steps, and a checker judges them.*

**Lean** is a **proof assistant**, a language in which theorems and proofs are code. Its small core program, the **kernel**, checks every step and accepts only valid proofs.

This makes Lean an ideal training environment. [AlphaProof](https://research.google/pubs/olympiad-level-formal-mathematical-reasoning-with-reinforcement-learning/) learned by **reinforcement learning**, which means trying things and being rewarded for success, with Lean deciding what counts as success. Together with AlphaGeometry 2, it reached [silver-medal standard](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) at the 2024 International Mathematical Olympiad (IMO), with 28 of 42 points. People had first translated the problems into formal language.

### Research mathematics

The same approach has since moved from competitions to open problems:

- In May 2026, a Google DeepMind-led team reported that its agent [resolved 9 of the 353 open Erdős problems it attempted](https://arxiv.org/pdf/2605.22763v1) by combining LLMs with Lean. A much simpler agent, alternating between an LLM and the Lean compiler, later solved the same nine at a higher cost on the hardest.
- In November 2026, Levent Alpöge released a proof of the **Riemann Hypothesis**, one of the most famous open problems in mathematics, produced in collaboration with Anthropic's Claude. It consists of about 17 million lines of Lean. The Lean FRO and the Mathlib Initiative [certified the statement and the proof as correct](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) after independent rebuilds and checks with several proof checkers.

The second case shows why checking matters so much. No referee could read 17 million lines in a day. Trust came from the checkers and from confirming that the statement was the right one. It also separates **verification** from **understanding**: knowing *that* something is proved is not the same as seeing *why*.

## The gap that remains: did you ask the right question?

A checker confirms that a proof matches its *formal statement*. It cannot confirm that the formal statement matches what you *meant*. Turning informal language into formal language is called **autoformalization**, and errors there pass straight through.

This happens in practice. In the Erdős work, the agent solved two problems under one reading of "density", and [the statements then had to be amended](https://arxiv.org/pdf/2605.22763v1) to the intended reading, which the agent then solved too.

Compare this with [reasoning shortcuts](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md#the-characteristic-failure-reasoning-shortcuts). It is the same weakness in a new place: **the logic is sound, and the link between symbols and meaning is where trouble enters.** It is the symbol grounding problem again.

## Programs as the symbolic part

*Pattern B: the network proposes, and running the program checks.*

Code is a symbolic representation that happens to be executable, so it can be *tested*.

- **Program-aided reasoning:** instead of computing an answer in prose, the LLM writes a short program and an interpreter runs it. The arithmetic is then exact, though the program may still model the problem wrongly.
- **Program search:** [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) has an LLM propose changes to a program, scores each version automatically, and builds on the best. Among its results was a way to multiply 4×4 complex matrices with 48 multiplications, where using Strassen's 1969 method takes 49. The output is readable code, not a black box.
- **Coding agents:** write code, run the compiler and the tests, read the errors, and try again. Many developers use a propose-and-check system daily without calling it neuro-symbolic.

Tests are weaker than proofs. They check the cases they contain, and a system rewarded for passing tests may learn to pass the tests without solving the problem.

## Constrained generation

An LLM picks one **token** (a word fragment) at a time. **Constrained decoding** uses a formal grammar to block, at each step, any token that would make the output invalid. If the output finishes, it is then certain to be well-formed JSON, for example. (Output cut off by a length limit can still be broken.)

It is a small, practical, and widely used neuro-symbolic technique. Its guarantee covers only **syntax**. A perfectly formed JSON record can still contain the wrong price.

## Planning with a critic

Subbarao Kambhampati and colleagues argue that LLMs [cannot reliably plan by themselves](https://arxiv.org/pdf/2402.01817v1), but are useful as idea generators. In their **LLM-Modulo** framework, the model proposes a plan, a set of sound critics checks it, and the criticism goes back for another attempt. This is Pattern B, applied to [planning](03-Solvers-Search-and-Planning.md#what-steps-lead-there-planning).

## Is the symbolic part still needed?

This is an open debate, and the evidence points both ways.

**Evidence that networks need less help than expected.** In 2025, a year after the formal silver-medal result, an advanced version of Gemini reached [gold-medal standard at the IMO](https://deepmind.google/en/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/) with 35 points. It worked entirely in natural language, with no formal prover.

**Evidence that symbolic tools still matter.** Those answers needed expert human graders. As AI produces longer and harder arguments, human checking becomes the bottleneck, while a proof checker does not tire. The later research results above leaned on Lean for just that reason.

One way to reconcile the two is that the symbolic part is shifting **from doing the reasoning to verifying it**. How well a network reasons and whether you can *trust* a given result are separate questions, and better reasoning does not settle the second.

## Check your understanding

1. An LLM translates a contract into logic, and a solver proves that a payment is due. Name the step that is most in need of human review.
2. Why did AlphaGeometry need a network at all, if its symbolic engine was sound?

<details>
<summary>Answers</summary>

1. The translation. The solver's proof is reliable, but only about the formal version of the contract.
2. Soundness means it never proves anything false. It could still get stuck, because it could not invent the extra points that many proofs need.

</details>
