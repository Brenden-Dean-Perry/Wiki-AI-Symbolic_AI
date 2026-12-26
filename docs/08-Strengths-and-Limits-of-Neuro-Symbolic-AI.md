[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Learning Through Logic](07-Learning-Through-Logic.md) | [Next: Modern Systems →](09-Modern-Systems.md)

# Strengths and Limits of Neuro-Symbolic AI

> **In brief:** Combining the halves can reduce the need for labels and make rules enforceable. But a hybrid can also give right answers while misunderstanding its own symbols. To catch that, you must test the symbols themselves, and not only the final answers.

## At a glance

| Strengths | Limits |
| --- | --- |
| Handles raw input *and* applies exact rules | Two technologies to build, test, and maintain |
| Can learn from fewer or weaker labels | Needs knowledge that is available and correct |
| Can guarantee rules, if they run at the time of use | Many designs only *encourage* the rules |
| Reasoning steps can be inspected | The perception step stays opaque |
| Rules can be changed without retraining | Changing the *symbols* usually does need retraining |
| Can generalize to longer or larger problems | Exact inference may not scale |
| | **Reasoning shortcuts:** right answers from wrong concepts |

These benefits are possible, not automatic. Which ones you get depends on the [design pattern](06-Neuro-Symbolic-Design-Patterns.md#comparing-the-patterns).

## Where the strengths come from

**Fewer labels.** In the [digit addition example](07-Learning-Through-Logic.md#working-code), the rules of arithmetic replaced every digit label. Knowledge and data are partly interchangeable: what you can state, you do not need to demonstrate.

**Handling larger problems.** Once the network reads single digits, exact addition handles numbers of any length. A network trained end to end on two-digit sums has no such assurance on ten-digit ones.

**Local changes.** If a tax threshold moves, you edit a rule. In a purely neural system, the old threshold is spread across the weights.

## The characteristic failure: reasoning shortcuts

You might expect that if the logic is correct and the final answers are correct, then the symbols in between must be correct too. **They need not be.** A [**reasoning shortcut**](https://arxiv.org/pdf/2305.19951) occurs when a system gets the right labels, consistent with its rules, by using concepts that mean something other than intended.

> **Analogy.** A student swaps the meanings of "left" and "right", and so does the friend giving directions. They always arrive. Nobody notices until one of them talks to a third person.

### See it happen

This is the program from the [previous page](07-Learning-Through-Logic.md#working-code) with one change: the rule is **XOR** instead of addition. XOR is 1 when two digits differ, and 0 when they match. It trains on images of 0 and 1 only, from six different random starting points.

```python
import numpy as np
from sklearn.datasets import load_digits

X, digit = load_digits(n_class=2, return_X_y=True)   # only images of 0 and 1
X = np.hstack([X / 16.0, np.ones((len(X), 1))])

def perceive(images, W):
    z = images @ W
    e = np.exp(z - z.max(axis=1, keepdims=True))
    return e / e.sum(axis=1, keepdims=True)          # P(digit | image)

a, b = np.meshgrid([0, 1], [0, 1], indexing="ij")
consistent = np.stack([(a ^ b) == y for y in (0, 1)]).astype(float)   # the rule is now XOR

for seed in range(6):
    rng = np.random.default_rng(seed)
    W = rng.normal(0, 0.1, (65, 2))
    for step in range(2000):
        i, j = rng.integers(len(X), size=(2, 32))
        y = digit[i] ^ digit[j]                      # the only label the training sees
        pa, pb = perceive(X[i], W), perceive(X[j], W)
        allowed = pa[:, :, None] * pb[:, None, :] * consistent[y]
        posterior = allowed / allowed.sum(axis=(1, 2), keepdims=True)
        W -= 0.5 / 32 * (X[i].T @ (pa - posterior.sum(axis=2))
                       + X[j].T @ (pb - posterior.sum(axis=1)))

    guess = perceive(X, W).argmax(axis=1)
    i, j = rng.integers(len(X), size=(2, 5000))      # score on fresh random pairs
    xor_accuracy = ((guess[i] ^ guess[j]) == (digit[i] ^ digit[j])).mean()
    print(f"seed {seed}: XOR accuracy {xor_accuracy:.2f}, digit accuracy {(guess == digit).mean():.2f}")

# seed 0: XOR accuracy 1.00, digit accuracy 1.00
# seed 1: XOR accuracy 1.00, digit accuracy 0.00
# seed 2: XOR accuracy 1.00, digit accuracy 1.00
# seed 3: XOR accuracy 1.00, digit accuracy 0.00
# seed 4: XOR accuracy 1.00, digit accuracy 1.00
# seed 5: XOR accuracy 1.00, digit accuracy 0.00
```

Every run is perfect on the task. Yet in half of them, the network calls **every 0 a 1, and every 1 a 0**.

The rule was right, and so was every label. The trouble is that swapping both digits leaves XOR unchanged:

| True digits | XOR | Digits as the swapped network reads them | XOR |
| --- | --- | --- | --- |
| 0, 0 | 0 | 1, 1 | 0 |
| 0, 1 | 1 | 1, 0 | 1 |
| 1, 1 | 0 | 0, 0 | 0 |

The training signal cannot tell the two readings apart, so the random starting point decides. More data of the same kind will not help.

### Why addition worked and XOR did not

With addition, some sums have only one explanation. A sum of 0 forces both images to be 0. Once 0 is known, a sum of 1 identifies 1, and so on upwards. The knowledge **pins down** every concept.

Remove those informative examples, and shortcuts return. Suppose the training set held only the pairs (4, 5) → 9 and (3, 2) → 5. There are 60 ways to assign values to those four digits that give both sums, and only one is right.

So the danger depends on the rules *and* the data together. The useful question is: **could I relabel the concepts and still satisfy every rule on every training example?** If so, a shortcut exists.

### Why it matters

A self-driving system might learn "stop for pedestrians or red lights" from recordings of when drivers stopped. If it confuses the two concepts, every stop still looks correct. Now add a rule that uses only one of them, such as "sound the horn only for pedestrians", and the error surfaces, in a system whose logic appeared verified.

It also undermines the explanation. "Stopped because of the red light" is a clear, inspectable, and false reason.

### What helps

| Mitigation | How it works | Limit |
| --- | --- | --- |
| Label some concepts | A few direct digit labels rule out the swap | Costs annotation effort |
| Add tasks that share concepts | A second rule that breaks the symmetry, such as adding the digits as well | You need such a task |
| Reconstruction | Require the concept to be good enough to redraw the input | A consistent swap can still pass |
| Express uncertainty | Make the model report doubt between equally valid readings | Reveals the problem without fixing it |
| Process objects separately | Prevents one object's reading from depending on another | Removes some shortcuts, not all |

Researchers describe these shortcuts as [difficult to deal with](https://arxiv.org/html/2305.19951v2), and cheap mitigation is still open research. The minimum defense is simple: **label a small test set at the concept level, and measure concept accuracy as well as task accuracy.** In the example above, checking even a handful of labeled digits would expose the problem at once.

## Other limits in practice

**Guarantees hold only relative to the symbols.** "The car never proceeds when `light = red`" says nothing about a red light that was perceived as green. The guarantee starts *after* perception.

**Wrong rules are enforced faithfully.** A rule with a missing exception does steady harm. Networks trained on data sometimes absorb an unstated exception, and a hard rule never will.

**Benchmarks are often small.** Many research results come from tasks like digit addition, where the rules are complete and tiny. Success there does not show that a method survives thousands of incomplete, conflicting rules.

**The comparison may be unfair.** When a hybrid beats a pure network, ask whether the network could have used the same knowledge in another form, such as extra training data.

## Check your understanding

1. A system learns digits from their **product** only. Digits range from 0 to 9. Name a kind of training pair that carries almost no information about one of the digits.
2. Your system is 99% accurate on the task, and its rules were formally verified. What is still untested?

<details>
<summary>Answers</summary>

1. Any pair containing a 0. The product is 0 whatever the other digit is.
2. Whether the learned concepts mean what the rules assume. That needs concept-level labels.

</details>
