[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Neural Networks as the Counterpart](05-Neural-Networks-as-the-Counterpart.md) | [Next: Learning Through Logic →](07-Learning-Through-Logic.md)

# Neuro-Symbolic Design Patterns

> **In brief:** There are four practical ways to combine the halves. The network perceives and symbols reason; the network proposes and symbols check; the network guides a symbolic search; or symbols help to train the network. Only the first three apply the rules when the system is running.

"Neuro-symbolic" names a family of designs, not one architecture. They differ in a simple question: **which part is in charge, and what passes between them?**

## The basic pipeline

Start with the most intuitive design. A network perceives, and a symbolic part reasons.

```mermaid
flowchart LR
    X[Camera image] --> N[Neural network]
    N -->|"red 0.90<br/>green 0.08<br/>yellow 0.02"| G{{Interface}}
    G -->|"light = red"| R[Rules and<br/>inference engine]
    KB[(Traffic rules)] --> R
    R --> Y[Stop]
    R --> E[Explanation]
```

The interesting part is the **interface**, where numbers become symbols. There are two basic choices:

- **Hard:** take the most likely symbol (`red`) and discard the rest. This is simple and works with any reasoning engine. But the 10% doubt is lost, and because picking a winner is a jump, no gradient flows back. A reasoning error cannot teach the network directly, though [abductive learning](07-Learning-Through-Logic.md#approach-3-abductive-learning) offers a way around this.
- **Soft:** pass the full probabilities on, and reason over all the possibilities, weighted. The doubt survives, and the network can be trained through the reasoning. The price is much more computation.

> **Analogy.** A hard interface is a colleague who tells you "it's red". A soft one says "90% red, though it could be green". With the second you can weigh the report against other evidence, and later tell them how wrong they were. The comparison breaks down on cost: a person can hold a few alternatives in mind, but the number of combinations that a soft interface must consider can grow exponentially.

## Four patterns to design with

A useful way to tell designs apart is to ask *what job the symbolic part does*.

### Pattern A: Network perceives, symbols reason

```mermaid
flowchart LR
    I[Raw input] --> N[Network] --> S[Symbols] --> R[Reasoner] --> O[Answer]
```

**Use when** the input is messy but the rules are known: reading forms and then applying tax rules, or detecting objects and then checking safety regulations.

**Watch for** perception errors. The reasoning can be perfect and still deliver a wrong answer from a misread input.

### Pattern B: Network proposes, symbols check

```mermaid
flowchart LR
    P[Problem] --> N[Network<br/>proposes]
    N --> C{Symbolic<br/>checker}
    C -->|valid| O[Accepted answer]
    C -->|"invalid, with reasons"| N
```

**Use when** checking an answer is far easier than finding it: proofs, code with tests, schedules, plans.

**Why it is powerful:** the network can be wrong most of the time, because only checked answers get through. The network's quality decides *how soon* you get an answer, or whether you get one at all. The checker decides whether it is *correct*. AlphaProof and many coding agents are built this way.

**Watch for** a checker that verifies the wrong thing. See [Modern Systems](09-Modern-Systems.md#the-gap-that-remains-did-you-ask-the-right-question).

### Pattern C: Network guides, symbols search

The symbolic search runs the show and asks the network which branch looks promising. The network plays the role of the [heuristic](03-Solvers-Search-and-Planning.md#heuristic-search-and-planning) that used to be written by hand.

**Use when** the rules are exact but the space is enormous: games, theorem proving, chemical synthesis routes.

**Watch for** cost, since the network may be called at every step.

### Pattern D: Symbols train the network

Rules are used during training, as an extra penalty for outputs that break them. Afterwards, the network usually runs alone.

**Use when** labels are scarce but you know constraints that every answer must satisfy, or when the final model must be fast.

**Watch for** a false sense of safety. The rules *encouraged* compliance and do not *enforce* it. The [next page](07-Learning-Through-Logic.md) shows how this works.

## Comparing the patterns

| | Rules enforced on the final answer? | Network learns from the rules? | Main cost |
| --- | --- | --- | --- |
| A. Perceive, then reason | Yes, relative to the perceived symbols | Only with a soft interface | Perception errors |
| B. Propose, then check | Yes | Only if you train on the checker's verdicts | Repeated attempts |
| C. Guide the search | Yes | Often, from the results of past searches | Many network calls |
| D. Rules in training | **No** | Yes | More complex training |

The patterns combine. AlphaProof uses B and C together, and then trains on its own checked proofs.

## A design procedure

1. **Separate what is known from what must be learned.** If you can state it exactly, write it as a rule. If you can only show examples, learn it.
2. **Define the symbols at the boundary.** Use concepts that both sides can handle: recognizable from the data, and meaningful in the rules.
3. **Decide where a guarantee is needed.** If a violation is unacceptable, the rules must run when the system is *used* (A, B, or C), not only during training.
4. **Choose hard or soft.** Begin with hard, because it is simpler. Move to soft when you must train the network without labels for the symbols, or when lost uncertainty causes errors.
5. **Measure the parts separately.** Test the accuracy of the symbols, and not just of the final answer. [Strengths and Limits](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md) shows why skipping this is dangerous.

### Worked example: checking expense claims

A company wants to approve claims from photographed receipts, under a written policy.

1. *Known:* the policy, such as "meals over $75 need a manager's approval". *Learned:* reading a crumpled receipt.
2. *Boundary symbols:* `category`, `amount`, `date`, `vendor`.
3. *Guarantee needed:* yes, since the policy must never be broken. So the rules run on every claim: Pattern A.
4. *Interface:* hard, with one addition. If the network's confidence in a field is low, send the claim to a person.
5. *Measure:* the accuracy of each extracted field, and separately the correctness of the rules on hand-entered data.

When the policy changes, someone edits a rule. Nothing is retrained.

## Kautz's six types

*Reference. Skip this on a first reading, and come back when a paper mentions "Type 3".*

The most widely cited classification comes from a 2020 lecture by Henry Kautz, *The Third AI Summer*. He gave only brief descriptions, so [later authors differ on the details](https://arxiv.org/pdf/2202.12205). In his notation, `A[B]` means that B is a subroutine inside A.

| Type | Notation | Idea | Example | Closest pattern |
| --- | --- | --- | --- | --- |
| 1 | Symbolic Neuro symbolic | Symbols in, neural processing, symbols out | A language model translating text | None |
| 2 | Symbolic[Neuro] | A symbolic program in charge, calling a network for judgment | AlphaGo: tree search guided by networks | C |
| 3 | Neuro \| Symbolic | Two cooperating parts, each doing its own job | DeepProbLog: a network reads images, logic reasons over them | A |
| 4 | Neuro: Symbolic → Neuro | Symbolic knowledge shapes the training; the result is a plain network | A network trained on data generated by a symbolic math system | D |
| 5 | Neuro with embedded Symbolic (written as a subscript) | Logic rules turned into part of the network's own math | Logic Tensor Networks | D |
| 6 | Neuro[Symbolic] | A network in charge, with true symbolic reasoning inside it | Largely an aspiration when proposed | None |

Type 1 is broad enough to include nearly every language model, so calling a system "neuro-symbolic" because of it says little. Type 6 is the loosest. Some people count a language model that calls a solver as a tool, while others reserve the label for something more tightly integrated.

## Check your understanding

1. A network suggests chess moves, and a rules engine discards illegal ones. Which pattern is it?
2. Why can Pattern D not be used alone to guarantee a safety rule?

<details>
<summary>Answers</summary>

1. Pattern B in its simplest form: the network proposes and the symbols check. If a search explored moves with the network's advice, it would be Pattern C.
2. The rule only affected the weights during training. When the system runs, nothing checks the output, so an unusual input can still produce a violation.

</details>
