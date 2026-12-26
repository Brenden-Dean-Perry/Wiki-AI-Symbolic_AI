[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Neuro-Symbolic Design Patterns](06-Neuro-Symbolic-Design-Patterns.md) | [Next: Strengths and Limits of Neuro-Symbolic AI →](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md)

# Learning Through Logic

> **In brief:** If the network outputs probabilities, logic can work out how likely the known answer was, and which guesses best explain it. Training then moves the network toward those guesses. This lets a network learn things that nobody labeled.

This is the most technical page. If you want only the idea, read as far as the worked trace, then go to [the next page](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md). The page answers one question: **how can a logical rule teach a neural network?**

The obstacle was introduced [earlier](05-Neural-Networks-as-the-Counterpart.md#where-logic-gets-in-the-way): networks learn from smooth slopes, and logic jumps between true and false. There are three main ways around it.

| Approach | Replaces "is the rule true?" with | Examples |
| --- | --- | --- |
| **Probabilistic logic** | How *probable* is it that the rule is true? | DeepProbLog, semantic loss, Scallop |
| **Fuzzy logic** | *To what degree* is the rule true? | Logic Tensor Networks |
| **Abductive learning** | Which symbols *would have made* it true? | ABL |

## The standard teaching problem: adding digits

You have pairs of handwritten digit images. The only label is their **sum**. Nobody tells you what the individual digits are.

```text
[image of a 3] + [image of a 5]  →  8
```

The goal is a network that reads single digits. The knowledge available is ordinary addition. This task, known as **MNIST-Addition** after a dataset of handwritten digits, was introduced with DeepProbLog in 2018.

It is an example of **weak supervision**: the labels are indirect. The logic has to work out what the sum implies about each digit.

## Approach 1: probabilistic logic

**The idea.** Let the network give a probability for each digit. The probability of a sum is the total probability of every pair of digits that produces it:

$$P(\text{sum}=s) = \sum_{a+b=s} P(a)\,P(b)$$

Here $a$ and $b$ are the possible digits in the first and second image, and the sum runs over all pairs that add up to $s$. The formula contains only multiplication and addition, so it is smooth, and gradients flow through it.

### A worked trace, and the general name

Suppose the network is unsure about both images:

- First image: 3 with probability 0.7, or 8 with probability 0.3
- Second image: 5 with probability 0.8, or 0 with probability 0.2

| First | Second | Probability | Sum |
| --- | --- | --- | --- |
| 3 | 5 | 0.7 × 0.8 = 0.56 | **8** |
| 3 | 0 | 0.7 × 0.2 = 0.14 | 3 |
| 8 | 5 | 0.3 × 0.8 = 0.24 | 13 |
| 8 | 0 | 0.3 × 0.2 = 0.06 | **8** |

We are told that the sum is 8. Two rows survive, with a total of 0.62. Within them, "3 and 5" holds 0.56 ÷ 0.62 = 0.90 of the probability.

Beliefs that have been updated to take new evidence into account are called the **posterior**.

So the label raises the belief in "first image is 3" from 0.70 to 0.90, and in "second image is 5" from 0.80 to 0.90. **Nobody labeled either image, yet the logic produced a training signal for both.** Training nudges the network toward these updated beliefs.

The general name for "add up the weights of all assignments that satisfy a formula" is **weighted model counting** (WMC).

### Working code

This trains on real handwritten digits using only the sums. The network is a single layer, to keep the logic in view. The loop does exactly what the trace did, for 64 pairs of images at a time:

1. Ask the network for its digit probabilities.
2. Multiply them, to get the probability of every pair.
3. Erase the pairs that do not match the known sum.
4. Rescale what is left, so that it adds up to 1. This is the posterior.
5. Move the network's predictions toward it.

```python
import numpy as np
from sklearn.datasets import load_digits

rng = np.random.default_rng(0)
X, digit = load_digits(return_X_y=True)          # 1,797 real 8x8 handwritten digits
X = np.hstack([X / 16.0, np.ones((len(X), 1))])  # scale pixels, add a bias input
train, test = np.arange(1400), np.arange(1400, len(X))

W = rng.normal(0, 0.01, (65, 10))                # the "network": one softmax layer

def perceive(images):
    z = images @ W
    e = np.exp(z - z.max(axis=1, keepdims=True))
    return e / e.sum(axis=1, keepdims=True)      # P(digit | image)

# The symbolic knowledge: consistent[s, a, b] is 1 exactly when a + b == s.
a, b = np.meshgrid(range(10), range(10), indexing="ij")
consistent = np.stack([(a + b == s) for s in range(19)]).astype(float)

for step in range(4000):
    i, j = rng.choice(train, 64), rng.choice(train, 64)
    s = digit[i] + digit[j]                      # the only label the training sees
    pa, pb = perceive(X[i]), perceive(X[j])

    joint = pa[:, :, None] * pb[:, None, :]      # P(a, b | images)
    allowed = joint * consistent[s]              # keep only pairs that explain the sum
    posterior = allowed / allowed.sum(axis=(1, 2), keepdims=True)

    # Gradient of -log P(sum): move each prediction toward its posterior.
    W -= 0.5 / 64 * (X[i].T @ (pa - posterior.sum(axis=2))
                   + X[j].T @ (pb - posterior.sum(axis=1)))

print("digit accuracy:", round((perceive(X[test]).argmax(1) == digit[test]).mean(), 3))
# digit accuracy: 0.922
```

The network reads unseen digits with 92% accuracy without ever having been shown a digit label. For comparison, an ordinary linear classifier (logistic regression) given *every* digit label scored about 92% on the same split. In this small case, the rules of addition made up for the missing labels. Do not expect such a clean result in general. This task is easy, its rules are complete, and both models are equally simple.

Map the code to the ideas:

- `perceive` is the neural part.
- `consistent` is the symbolic part. Replace it with multiplication, and the same loop learns from products.
- `joint * consistent[s]` applies the logic, and is the "surviving rows" step from the table.
- `posterior.sum(axis=2)` adds up the pairs to get the updated belief about the first image alone.
- `pa - posterior...` is the correction: what the network believed, minus what the logic says it should believe.

### The cost

The code lists every combination. That is fine for two digits, with 100 combinations. For two ten-digit numbers, there would be 10²⁰. Addition has a shortcut, since it can be worked out column by column, but most rule sets have no such convenient structure. In general, exact WMC is **intractable**, meaning that no known method avoids exponential growth in the worst case. Systems respond in two ways:

- **Knowledge compilation** converts the logic once into a compact circuit that can be evaluated quickly many times. DeepProbLog does this. The circuit can still be huge.
- **Approximation** keeps only the most important explanations. [Scallop takes this route](https://arxiv.org/pdf/2503.24123), and lets the user choose how much to keep.

## Semantic loss: a rule as a penalty

So far, the rule connected the network to the label. Sometimes you have ordinary labels *plus* a separate rule that every output should obey. **Semantic loss**, [introduced by Xu and colleagues in 2018](https://proceedings.mlr.press/v80/xu18h.html), adds a penalty based on the probability that the rule holds:

$$L = -\log P(\text{rule is satisfied})$$

When the rule is certain to hold, the penalty is $-\log 1 = 0$. As the probability of satisfying it nears zero, the penalty grows without limit.

Take the rule "exactly one light is on":

```python
import math

def exactly_one(p):
    """Probability that exactly one of several independent yes/no outputs is true."""
    return sum(
        p[i] * math.prod(1 - p[j] for j in range(len(p)) if j != i)
        for i in range(len(p))
    )

for name, p in {
    "confident": [0.98, 0.01, 0.01],
    "undecided": [0.50, 0.50, 0.50],
    "two at once": [0.95, 0.95, 0.01],
}.items():
    prob = exactly_one(p)
    print(f"{name:12} P(rule holds) = {prob:.3f}   semantic loss = {-math.log(prob):.3f}")

# confident    P(rule holds) = 0.961   semantic loss = 0.040
# undecided    P(rule holds) = 0.375   semantic loss = 0.981
# two at once  P(rule holds) = 0.094   semantic loss = 2.364
```

This penalty needs *no label at all*, so it can be computed on unlabeled images. It pushes the network to commit to one answer, without saying which.

This is Pattern D from the [design patterns](06-Neuro-Symbolic-Design-Patterns.md#pattern-d-symbols-train-the-network). The rule is absent once training ends, so nothing prevents a violation later.

## Approach 2: fuzzy logic

**Fuzzy logic** lets a statement be *partly* true, on a scale from 0 to 1. The logical connectives become arithmetic. In one common version (the *product* version):

| Logic | Fuzzy formula | With $a=0.9$, $b=0.2$ |
| --- | --- | --- |
| NOT a | $1-a$ | 0.10 |
| a AND b | $a \times b$ | 0.18 |
| a OR b | $a+b-ab$ | 0.92 |
| a implies b | $1-a+ab$ | 0.28 |

Everything is smooth, and each formula takes one pass to compute, so it scales far better than counting models. **Logic Tensor Networks** (LTN) use this approach to turn first-order formulas into a training objective.

> **Degrees of truth are not probabilities.** "The glass is 0.5 full" (a degree) differs from "there is a 0.5 chance that the glass is full" (a probability). Fuzzy logic describes the first kind.

The scaling is paid for in fidelity:

- **Equivalent formulas get different values.** In logic, "a AND a" is just "a". Here, with $a=0.9$, it becomes 0.81. So the way you *write* a rule changes what the network learns.
- **Rules can be satisfied for the wrong reason.** Take "red implies stop", with red = 0.9 and stop = 0.2, for a truth of 0.28. Training can raise it by increasing "stop", as intended, or by *decreasing "red"*. The network can satisfy the rule by refusing to see red lights.

The second problem is not limited to fuzzy logic, and it is the subject of the [next page](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md).

## Approach 3: abductive learning

**Abductive learning** keeps the logic exact and outside the gradient entirely. It uses [abduction](02-Reasoning-with-Rules.md#three-kinds-of-inference): reasoning from a result back to a likely cause.

1. The network guesses the symbols: "3 and 4".
2. The logic checks: 3 + 4 = 7, but the label says 8. Contradiction.
3. The logic finds the smallest revision that fits, such as "3 and 5".
4. The network is trained on that revision, as if it were a true label. This is a **pseudo-label**.
5. Repeat.

Because the logic is never differentiated, *any* reasoning engine will do. The risk is step 3: "4 and 4" fits equally well. A wrong revision early on can be reinforced.

## Which one to use

| | Probabilistic | Fuzzy | Abductive |
| --- | --- | --- | --- |
| Faithful to the logic | Yes | Approximately | Yes |
| Scales to large rule sets | Poorly without approximation | Well | Depends on the solver |
| Works with any reasoner | No | No | Yes |
| Meaning of the numbers | Clear (probability) | Less clear (degree) | None needed |

## Check your understanding

1. In the worked trace, suppose that the label were 13 instead of 8. What would the logic conclude?
2. Why does the semantic loss for "exactly one" not tell the network *which* output to choose?

<details>
<summary>Answers</summary>

1. Only the row "8 and 5" sums to 13, so belief in "first is 8" and "second is 5" would both become 1. The label contradicts the network's favorite guess for the first image, which gives a strong correction.
2. The rule is symmetric. It holds equally well whichever output is on, so it carries no information about the choice.

</details>
