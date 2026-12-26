[← Symbolic and Neuro-Symbolic AI](../README.md) | [Next: Reasoning with Rules →](02-Reasoning-with-Rules.md)

# Symbolic AI Foundations

> **In brief:** Symbolic AI writes knowledge as readable statements, kept separate from the program that uses them. The main design decision is how much the language of those statements can say, because saying more makes reasoning harder.

A symbolic AI system has two parts: a **representation** of what is known, and a **procedure** that derives new knowledge from it. This page covers the first part and how a whole system is designed. [The next page](02-Reasoning-with-Rules.md) covers the second.

Five logic signs appear in this wiki. You can always read them as words:

| Sign | Read it as | Example |
| --- | --- | --- |
| `=>` | implies, or "if ... then" | `red => stop` |
| `∧` | and | `red ∧ moving` |
| `¬` | not | `¬red` |
| `∀x` | for every x | `∀x (Car(x) => Vehicle(x))`: every car is a vehicle |
| `∃x` | there is some x | `∃x Red(x)`: something is red |

## What counts as a symbol

A **symbol** is a discrete token that stands for something else. `Paris` stands for a city, and `capital_of` stands for a relationship. Two properties matter:

- **Symbols are discrete.** Something either is the symbol `cat` or is not. There is no token 40% of the way from `cat` to `dog`.
- **Symbols compose.** Small expressions build larger ones: `capital_of(Paris, France)`, then `believes(Ana, capital_of(Paris, France))`. A finite vocabulary can express unlimited ideas, much as a finite set of words gives unlimited sentences.

The computer does not look at what a symbol means. It works only on **form**: from `A` and `A => B`, it may write down `B`, whatever `A` and `B` stand for. This is useful only because the allowed steps are chosen to *preserve truth*. If the starting statements are true, so is everything derived from them.

> **Clarification.** Every computer program manipulates symbols in some sense. What sets symbolic AI apart is that the *knowledge itself* is stored as explicit, readable expressions, separate from the code that uses it. An `if` statement buried in a program is not a rule that the system can inspect, explain, or reason about.

## Ways to represent knowledge

### One idea, said three ways

Take the thought "cars at a red light must stop", and watch what each language can do with it.

1. **Propositional logic** treats each statement as a single true-or-false unit: `car1_at_red => car1_must_stop`. It is simple, but it knows nothing about cars in general. A second car needs a second rule, `car2_at_red => car2_must_stop`, and so on for every car.
2. **First-order logic** looks inside the statement. It has objects, and **predicates**, which are properties or relations such as `AtRed(x)`. One rule now covers every car, including ones not built yet: `∀x (Car(x) ∧ AtRed(x) => MustStop(x))`.
3. **Production rules** say it as an instruction: `IF x is a car AND x is at a red light THEN x must stop`. This is the format that expert systems made popular, because specialists can read it.

Moving from the first to the second gained a lot, and it has a price. The more a language can say, the harder it is to compute with. This is the trade-off of **expressiveness against tractability** (a problem is *tractable* when it can be solved in reasonable time), and it runs through the whole subject.

### The main options

| Representation | Knowledge looks like | Good at | Weak at |
| --- | --- | --- | --- |
| **Propositional logic** | `red => stop` | Fast, mature solvers | Cannot say "all" or "some" |
| **First-order logic** | `∀x (Car(x) => Vehicle(x))` | General statements about objects | Inference may never finish |
| **Production rules** | `IF ... THEN ...` | Expert know-how, explanations | Many rules interact unpredictably |
| **Knowledge graph** | `(Paris) -capital_of-> (France)` | Large webs of facts | Expressing complex rules |
| **Frames** | A `Car` template with slots and default values | Typical objects, inheritance | Exceptions to the defaults |
| **Ontology** | "Every truck is a vehicle" | Shared vocabularies, automatic classification | Limited on purpose, so that reasoning always finishes |

If you program, frames will look familiar. They resemble classes with default field values, and the two ideas grew up in the same period.

An **ontology** here is a formal vocabulary for a subject: which categories exist, how they relate, and what must be true of them. It is what lets two databases agree that `automobile` and `car` mean the same thing.

## What to do about missing facts

Every knowledge base is incomplete, so a designer must decide what silence means.

- **Closed-world assumption:** what is not known to be true is taken as false. A flight that is not in the timetable does not exist. Databases and Prolog-style systems work this way.
- **Open-world assumption:** what is not known is simply unknown. If a medical record lists no allergy, that does not prove there is none. Classical logic and web ontologies work this way.

Picking the wrong one causes real errors. Treat a missing allergy record as "no allergy" and the system can recommend a harmful drug with a flawless-looking proof.

## Defaults and changing your mind

Classical logic is **monotonic**: adding a fact can never remove a conclusion. Everyday reasoning is not like that.

1. You hear that Tweety is a bird, so you conclude that Tweety flies.
2. You then learn that Tweety is a penguin, so you withdraw the conclusion.

**Non-monotonic reasoning** covers methods that allow this, such as default logic and **answer set programming** (which searches for consistent sets of beliefs given rules with exceptions). The need for it is one reason that "just write it in logic" proved harder than it sounds.

## How a symbolic system is designed

The classic structure keeps knowledge and reasoning apart:

```mermaid
flowchart LR
    E[Domain expert] --> K[Knowledge engineering]
    K --> KB[(Knowledge base<br/>facts and rules)]
    U[User or sensor input] --> W[Working memory<br/>current facts]
    KB --> I[Inference engine]
    W --> I
    I --> W
    I --> A[Conclusion]
    I --> X[Explanation<br/>which rules fired]
```

Building one usually goes like this:

1. **Scope the questions.** List concrete questions that the system must answer, such as "may this vehicle proceed?". These **competency questions** show what knowledge is needed, and later serve as tests.
2. **Choose the vocabulary.** Decide on the objects, categories, and relations. Mistakes here are the most expensive, because every rule is written in these terms.
3. **Choose the representation.** Use the *least* expressive language that can state the knowledge.
4. **Acquire the knowledge.** Interview experts, encode documents, or import data. This work is called **knowledge engineering**.
5. **Choose the reasoning method.** It depends on the question: deriving consequences, proving a goal, satisfying constraints, or planning actions.
6. **Validate.** Check for contradictions, unreachable rules, and missing cases, and compare answers with an expert's.
7. **Maintain.** The world changes, and so must the rules. This step has historically been underestimated.

Step 3 deserves emphasis. If your problem is "which of these 40 yes/no settings are compatible?", propositional logic and an off-the-shelf solver will beat a richer language that you then have to reason over yourself.

## Optional: the big claim behind the field

In 1976 Allen Newell and Herbert Simon turned this into a bold claim, the **physical symbol system hypothesis**: a physical system that manipulates symbols has the necessary and sufficient means for general intelligent action. "Sufficient" says that symbols are enough. "Necessary" says that nothing intelligent can do without them. Both halves are disputed, and the success of neural networks is the usual argument against the second.

## Check your understanding

1. Why is `if (temperature > 38) ShowWarning();` not usually called symbolic AI, though it encodes a rule?
2. A hotel system finds no booking under your name and says that you have no booking. Which assumption is it making?

<details>
<summary>Answers</summary>

1. The knowledge is welded into the program. The system cannot list the rule, explain it, combine it with others, or accept a new one without a code change.
2. The closed-world assumption. It is reasonable here, because the hotel's records are supposed to be complete.

</details>
