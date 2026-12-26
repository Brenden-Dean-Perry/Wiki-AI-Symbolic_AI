[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Modern Systems](09-Modern-Systems.md) | [Next: Choosing an Approach →](11-Choosing-an-Approach.md)

# Related Methods

> **In brief:** Neuro-symbolic AI is one of several ways to mix knowledge with learning. Use this page to recognize the neighbors, and to see which part of the problem each one solves.

*Optional.* These approaches sit near neuro-symbolic AI, share its goals, or supply its parts. Each entry says what it is and how it relates to the main topic.

## At a glance

| Method | Combines | In one line |
| --- | --- | --- |
| [Statistical relational AI](#logic-with-probability-statistical-relational-ai) | Logic + probability | Rules that can be uncertain |
| [Inductive logic programming](#learning-the-rules-inductive-logic-programming) | Logic + learning | Learn readable rules from examples |
| [Program synthesis](#learning-programs-program-synthesis) | Programs + learning | Learn code from examples |
| [Knowledge graph embeddings](#knowledge-graph-embeddings) | Facts + vectors | Turn a web of facts into geometry |
| [Graph neural networks](#graph-neural-networks) | Structure + networks | Networks that follow relationships |
| [Concept bottleneck models](#concept-bottleneck-models) | Named concepts + networks | Force a network to think in human terms |
| [Causal models](#causal-models) | Cause-effect structure + data | Predict what happens if you intervene |
| [Physics-informed networks](#physics-informed-neural-networks) | Equations + networks | Penalize answers that break physical laws |

## Logic with probability: statistical relational AI

Logic handles structure, and probability handles uncertainty. **Statistical relational AI** joins them, with no neural network required.

- **Markov logic networks** attach a weight to each logical rule. Breaking a rule makes a situation *less likely* instead of impossible. "Friends of smokers tend to smoke" can be stated without being an absolute law.
- **Probabilistic logic programming**, such as **ProbLog**, attaches probabilities to facts: `0.9 :: works(sensor)`. It then computes the probability of any conclusion.

**Relation to the main topic:** this is the direct ancestor of [learning through logic](07-Learning-Through-Logic.md). DeepProbLog is ProbLog with some of the probabilities supplied by a neural network.

## Learning the rules: inductive logic programming

Everything so far assumed that people write the rules. **Inductive logic programming** (ILP) learns them. Given:

- background facts: `parent(ann, bob)`, `parent(bob, cal)`
- a positive example: `grandparent(ann, cal)`
- a negative example: `grandparent(ann, bob)`

it searches for a rule that covers the positive cases and excludes the negative ones:

```text
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).
```

The result is readable, and can be learned from very few examples. The drawbacks are a huge search space, and sensitivity to noise: one wrong example can rule out the correct rule.

**Differentiable ILP** softens the search so that gradients can guide it, which tolerates noise better but demands much more memory and computation.

**Relation to the main topic:** it attacks the [knowledge acquisition bottleneck](04-Strengths-and-Limits-of-Symbolic-AI.md#the-knowledge-acquisition-bottleneck) directly.

## Learning programs: program synthesis

**Program synthesis** generalizes the idea from rules to programs: find code that satisfies a specification or a set of examples. Spreadsheet features that infer a formula from two or three filled-in cells do this.

Systems such as **DreamCoder** also learn a *library*. When a pattern recurs in several solutions, it becomes a named, reusable function, so later problems get easier. This is close to how people build up concepts.

**Relation to the main topic:** a neural network usually guides the search, which makes it a case of [Pattern C](06-Neuro-Symbolic-Design-Patterns.md#pattern-c-network-guides-symbols-search).

## Knowledge graph embeddings

A **knowledge graph** stores facts as triples: `(Paris, capital_of, France)`. An embedding method places each entity at a point in space, and treats each relation as a movement. In the simplest version, known as TransE:

$$\text{Paris} + \text{capital of} \approx \text{France}$$

Each name stands for a learned list of numbers. If the same movement applied to `Tokyo` lands near `Japan`, the model can suggest a fact that was missing.

**Relation to the main topic:** it gives symbols the built-in similarity that they lack, at the price of exactness. A suggested fact is plausible, not proved.

A related current practice is **retrieval from a knowledge graph**: looking up facts and giving them to an LLM, so that its answers rest on a maintained source.

## Graph neural networks

A **graph neural network** (GNN) works on nodes and connections. Each node repeatedly updates its numbers using those of its neighbors, so information spreads along the links. Molecules, road networks, and social networks are natural inputs.

**Relation to the main topic:** a GNN respects relational structure, as logic does, but its reasoning is still numeric and carries no guarantee. It is often used as the network inside a neuro-symbolic system, for instance to guide a solver.

## Concept bottleneck models

A **concept bottleneck model** predicts human-named concepts first, and the final answer only from those. For a bird: `wing color = black`, `beak = hooked`, then the species. A person can correct a wrong concept and watch the answer change.

**Relation to the main topic:** it resembles [Pattern A](06-Neuro-Symbolic-Design-Patterns.md#pattern-a-network-perceives-symbols-reason), but the second stage is usually learned instead of written as rules. It needs concept labels. Without them, it faces the same [shortcut problem](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md#the-characteristic-failure-reasoning-shortcuts).

## Causal models

A **causal model** states which variables influence which. This lets it answer questions that correlation cannot, such as "what would happen if we *changed* the price?" as opposed to "what do we see when the price *is* high?".

**Relation to the main topic:** the cause-and-effect diagram is explicit, symbolic knowledge, while the strengths of the effects are estimated from data. It is the same division of labor.

## Physics-informed neural networks

These add a penalty when a network's output violates a known equation, such as conservation of energy.

**Relation to the main topic:** this is [semantic loss](07-Learning-Through-Logic.md#semantic-loss-a-rule-as-a-penalty) with equations in place of logic. It inherits the same caveat: the law is encouraged, not enforced.
