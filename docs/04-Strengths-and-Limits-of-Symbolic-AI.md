[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Solvers, Search, and Planning](03-Solvers-Search-and-Planning.md) | [Next: Neural Networks as the Counterpart →](05-Neural-Networks-as-the-Counterpart.md)

# Strengths and Limits of Symbolic AI

> **In brief:** Symbolic AI is precise, explainable, and checkable. Its weaknesses are getting knowledge in, coping with the unexpected, and connecting symbols to the real world. Those weaknesses, more than faulty reasoning, are what ended its first boom.

## At a glance

| Strengths | Limits |
| --- | --- |
| **Explainable:** each conclusion traces to the rules and facts used | **Knowledge acquisition bottleneck:** someone must write it all down |
| **Verifiable:** you can prove properties of the system | **Brittle:** fails abruptly outside its rules |
| **Data-efficient:** one sentence can teach one rule | **Poor perception:** cannot turn raw pixels or sound into symbols |
| **Editable:** change a rule, and behavior changes exactly there | **Maintenance:** rule interactions multiply as the system grows |
| **Generalizes systematically:** a rule about `x` holds for every `x` | **Combinatorial explosion:** inference can be intractable |
| **Predictable:** behavior follows from rules that you can read | **Uncertainty is awkward:** classical logic knows only true and false |

## The strengths, explained

**Systematic generalization** is the least appreciated of these. If you know `ancestor` as a rule, you can apply it to a family of 5 or 5 million people, with names never seen before, and it is equally correct. The rule contains a *variable*, so it does not depend on the examples. A system that learned from families of up to five people carries no such guarantee.

**Verifiability** is why symbolic methods never left engineering. Chip designers, compiler writers, and railway signaling engineers use logical tools because "it worked in testing" is not good enough. A proof covers all cases, including those nobody thought to test.

> **Explainable does not always mean understandable.** A trace of three rules is an explanation. A machine-generated proof with a million steps is checkable, but it gives a human little insight.

## The limits, explained

### The knowledge acquisition bottleneck

Experts often cannot say what they know. A radiologist sees that a shadow "looks wrong". A cyclist cannot state the rules of balance. The philosopher Michael Polanyi called this **tacit knowledge**: we know more than we can tell. A system built only from what people can put into words misses it.

Common sense is worse, because there is so much of it and nobody thinks to mention it: water is wet, you cannot push with a rope, people are usually not inside two buildings at once. The Cyc project has been encoding such knowledge by hand since 1984, which shows both how far the approach can be pushed and how large the task is.

### Brittleness

A **brittle** system does not degrade gradually. A person facing an unfamiliar road sign makes a sensible guess. A rule system with no matching rule does nothing, or applies a rule that should not apply, with no sign that anything is wrong.

### Symbol grounding

What connects the token `cat` to actual cats? Inside the machine, `cat` is linked only to other tokens, such as `animal` and `whiskers`. In 1990 Stevan Harnad named this the **symbol grounding problem**. He compared it to learning Chinese from a Chinese-only dictionary: every definition leads to more symbols that you do not understand.

For a practitioner, the problem is concrete. Someone, or something, has to turn the world into the right symbols, and the reasoning is only as good as that step.

### The frame problem

When a robot moves a cup, what *stays the same*? The color of the walls does, along with nearly everything else, but logic does not assume that unless told. The **frame problem** is the difficulty of stating what an action does not change without listing endless non-effects. Planning languages adopt a convention ("anything not mentioned is unchanged"), which works in tidy domains and strains in messy ones.

### Uncertainty

Real evidence is graded: this symptom *suggests* that disease. Early systems attached improvised confidence numbers to rules. Principled answers came later, by joining logic to probability. See [Related Methods](10-Related-Methods.md).

## Two systems that show both sides

### MYCIN: it worked, and was not used

MYCIN, built at Stanford in the 1970s, recommended antibiotics for serious infections using a few hundred rules. In [a blinded evaluation](https://impact.dbmi.columbia.edu/~ehs7001/Buchanan-Shortliffe-1984/Chapter-31.pdf), eight outside specialists judged treatment plans for ten cases without knowing who wrote them. They rated 65% of MYCIN's plans acceptable. Stanford's own specialist faculty averaged 55.5%.

Yet its creators later wrote that it was [never used routinely in patient care](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-32.pdf). Among the reasons they gave was the difficulty of fitting it naturally into how doctors work.

The other reasons were practical too. A consultation could take 30 minutes or more, doctors had to type in results that often already existed on another computer, and the medical knowledge went out of date once key people left.

**The lesson:** good reasoning was not enough. Getting facts in, keeping knowledge current, and fitting into people's work decided the outcome.

### XCON: it was used, and became hard to maintain

XCON (also called R1) checked and completed orders for Digital Equipment Corporation's computers from 1980. It was a real commercial success, processing tens of thousands of orders. It also grew [from about 700 rules to 6,200 by 1987](https://en.wikipedia.org/wiki/Xcon), with roughly half of them changing every year.

**The lesson:** each new product changes some rules, and each changed rule may interact with thousands of others. The cost of upkeep grows faster than the rule count.

## A short history

| Period | What happened |
| --- | --- |
| 1956 | The Dartmouth workshop names the field. The Logic Theorist proves theorems from *Principia Mathematica* |
| 1960s to early 1970s | General problem solvers, A* search, planning, Prolog. Optimism runs high |
| Mid-1970s | **First AI winter:** funding falls as combinatorial explosion defeats toy methods at real scale |
| 1980s | **Expert systems** boom: programs that apply a specialist's knowledge as rules. Knowledge, not clever search, is seen as the key |
| Late 1980s to 1990s | **Second AI winter:** maintenance cost and brittleness end the boom. Statistical methods rise |
| 2010s | Deep learning transforms perception and language. Symbolic tools continue quietly in verification, planning, and databases |
| 2020s | Interest in combining the two grows quickly |

An **AI winter** is a period when funding and interest collapse after inflated expectations.

> **A common misreading** is that symbolic AI "failed". Much of it succeeded so well that it stopped being called AI. Type checkers, database query planners, route finders, tax software, and hardware verification all use its methods.

## Check your understanding

1. Which limit of symbolic AI does each story illustrate most: MYCIN, and XCON?
2. Why does a rule with a variable generalize in a way that a thousand examples do not?

<details>
<summary>Answers</summary>

1. MYCIN: getting real-world facts into symbols, plus integration into work. XCON: maintenance as rules multiply.
2. The rule states a claim about *every* value, so it covers unseen cases by construction. Examples only support a guess about them.

</details>
