[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Strengths and Limits of Symbolic AI](04-Strengths-and-Limits-of-Symbolic-AI.md) | [Next: Neuro-Symbolic Design Patterns →](06-Neuro-Symbolic-Design-Patterns.md)

# Neural Networks as the Counterpart

> **In brief:** Neural networks learn from examples by making many tiny corrections. They are good where symbolic AI is weak, and weak where it is strong. The difficulty in joining them is that learning needs smooth change, and logic jumps between true and false.

This page is a short detour. It explains only what you need to know about neural networks to see why anyone would join them to logic.

## How a neural network represents knowledge

A **neural network** is a function with many adjustable numbers, its **weights**. It multiplies inputs by weights, adds them up, applies a simple curve, and repeats this over many layers. **Training** means showing it examples, measuring the error with a **loss function** (a number that is low when the answers are good), and nudging every weight in the direction that lowers the loss.

### Learning in three steps, with numbers

Take the smallest possible network: one weight $w$, which predicts `output = w × input`. The input is 2, the right answer is 1, and we start at $w = 0$. The loss is the squared error.

| Step | $w$ | Output | Loss | Slope of the loss | New $w$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1.00 | −4.0 | 0 + 0.1 × 4.0 = 0.40 |
| 2 | 0.40 | 0.80 | 0.04 | −0.8 | 0.40 + 0.1 × 0.8 = 0.48 |
| 3 | 0.48 | 0.96 | 0.0016 | −0.16 | 0.48 + 0.1 × 0.16 = 0.496 |

The **gradient** is that slope: how much the loss changes when a weight changes slightly. A negative slope means that raising $w$ lowers the loss, so we raise it. The 0.1 is the **learning rate**, which keeps the steps small. After three steps the output is nearly right, and nobody told the network that $w$ should be 0.5. Real networks do this for millions of weights at once.

### Probabilities as output

A network that recognizes traffic lights produces a score for each color. A function called **softmax** turns scores into probabilities that add up to 1. For example, scores of 2, 1, and 0 become 0.67, 0.24, and 0.09. Higher scores get larger shares, and the result can be read as "67% red, 24% green, 9% yellow". These numbers are the network's own estimate, and networks can be confidently wrong.

### Where logic gets in the way

Learning depends on the slope. Suppose the final answer passes through a hard rule: "if red is above 0.5, stop; otherwise go". Moving red from 0.30 to 0.31 changes nothing in the outcome, so the slope is zero, and the network gets no hint about which way to adjust. At exactly 0.5, the outcome jumps.

> **This is the central technical conflict of the subject.** Neural networks learn by small, smooth steps. Logic jumps between true and false. Joining the two means either smoothing the logic, or keeping it outside the learning step.

A function that is smooth enough to have a useful slope is called **differentiable**. You will meet this word often in neuro-symbolic papers.

## Distributed representations

A symbolic system stores "cat" in one place. A network spreads it over many numbers, a **distributed representation**. The list of numbers that represents an item is its **embedding**.

Because embeddings are points in a space, similarity comes built in. The points for `cat` and `kitten` lie close together, so what the network learned about one partly transfers to the other. To a symbolic system, `cat` and `kitten` are as unrelated as `cat` and `carburetor` until someone writes a rule.

The cost is that you cannot simply open the network and read what it knows, or delete one belief. Researchers in **interpretability** have made progress on this, but nothing yet matches reading a rule.

## Opposite strengths

| | Symbolic | Neural |
| --- | --- | --- |
| Knowledge is | Explicit rules and facts | Weights spread across a network |
| Comes from | People, mostly | Data |
| Handles raw images, sound, and text | Poorly | Well |
| Handles noise and ambiguity | Poorly | Well |
| Handles long chains of exact steps | Well, reliably | Can do it, but errors can creep in |
| New rule | Add one line | Retrain, or hope that an instruction is followed |
| Explains itself | Yes, through its trace | Not directly |
| Guarantees | Possible | Rare |
| When it fails | No answer, or a rule applied where it should not be | Often a confident wrong answer |

The rows are nearly mirror images. That is the whole argument for combining them.

A popular analogy uses psychologist Daniel Kahneman's two modes of thought: fast, intuitive **System 1**, and slow, deliberate **System 2**. Networks resemble the first, and symbolic reasoning the second. It is a helpful mnemonic, not a theory of the brain, and it breaks down with modern models that can write out long deliberate reasoning.

## What about large language models?

A **large language model** (LLM) is a neural network trained to predict text. It blurs the table above in two ways:

- **Its input and output are symbols.** Words, code, and equations go in and come out, though the processing between is numeric.
- **It can reason in steps,** by writing intermediate steps before the answer. This is called **chain-of-thought**.

So do LLMs make symbolic AI unnecessary? They clearly remove a lot of the old knowledge bottleneck, since they have absorbed a vast amount of common sense from text. What they do not provide is a *guarantee*. A written chain of reasoning may contain an invalid step, and the final answer [does not always follow from the steps before it](https://arxiv.org/pdf/2305.12295). A proof checker's verdict does not have that problem. [Modern Systems](09-Modern-Systems.md) returns to this question with evidence on both sides.

## Check your understanding

1. Why does a hard true-or-false rule give a network nothing to learn from?
2. A network classifies a truck it has never seen as a truck. A rule system does not recognize it. Which property explains the difference?

<details>
<summary>Answers</summary>

1. Small changes to the weights usually leave the outcome exactly the same, so the slope is zero. Training gets no signal about which way to adjust.
2. Similarity in a distributed representation. The new truck lands near known trucks, while the rule needs an exact match with its conditions.

</details>
