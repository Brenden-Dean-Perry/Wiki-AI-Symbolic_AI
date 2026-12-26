[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Symbolic AI Foundations](01-Symbolic-AI-Foundations.md) | [Next: Solvers, Search, and Planning →](03-Solvers-Search-and-Planning.md)

# Reasoning with Rules

> **In brief:** Given facts and rules, you can work forward from the facts to see what follows, or backward from a question to see what would support it. Backward reasoning is the basis of the Prolog language, which you can try on this page.

## Three kinds of inference

| Kind | Pattern | Example | Certain? |
| --- | --- | --- | --- |
| **Deduction** | Rule + case → result | All cars at red must stop. This car is at red. It must stop. | Yes, if the premises are true |
| **Induction** | Cases + results → rule | Every car that I saw at red stopped. So cars stop at red. | No, it generalizes |
| **Abduction** | Rule + result → likely case | This car has stopped. Cars stop at red. Perhaps the light is red. | No, it is a best explanation |

Classical symbolic AI is strongest at deduction. Machine learning is mostly induction. Diagnosis is abduction, since a doctor reasons from symptoms back to a cause. Neuro-symbolic systems mix all three.

This page is about deduction. Two words describe how far you can trust a deduction procedure:

- **Sound:** everything it concludes truly follows. A sound procedure gives no false answers.
- **Complete:** everything that follows, it can conclude. A complete procedure misses nothing.

These are separate properties. A program that never concludes anything is perfectly sound, and useless.

## Forward chaining: from facts to conclusions

**Forward chaining** starts with the known facts and fires every rule whose conditions hold, repeating until nothing new appears. The [first example in the README](../README.md#a-first-example) does exactly this. It is **data-driven**, which suits monitoring: when a sensor reading arrives, work out everything it implies.

Its weakness is that it derives everything, including facts that nobody asked about.

## Backward chaining: from question to facts

**Backward chaining** starts with the question and works backwards to facts that would settle it. It is **goal-driven**, which suits diagnosis and querying. It is how the logic programming language **Prolog** works.

Suppose that we know who is whose parent, and want to know about ancestors. In words, there are two rules:

- Your parent is your ancestor.
- If someone is a parent of your ancestor, they are your ancestor too.

In Prolog, read `:-` as "if", and a comma as "and". Names starting with a capital letter are variables.

```prolog
parent(ann, bob).      % Ann is a parent of Bob
parent(bob, cal).

ancestor(X, Y) :- parent(X, Y).
ancestor(X, Z) :- parent(X, Y), ancestor(Y, Z).
```

To answer `ancestor(ann, cal)`, which asks "is Ann an ancestor of Cal?", the engine reasons:

1. Try the first rule. It needs `parent(ann, cal)`. No such fact exists, so this fails.
2. Try the second rule with `X = ann` and `Z = cal`. It needs `parent(ann, Y)` and then `ancestor(Y, cal)`.
3. The fact `parent(ann, bob)` matches, which sets `Y = bob`.
4. The new goal is `ancestor(bob, cal)`. The first rule needs `parent(bob, cal)`, which is a fact. **Proved.**

Step 3 relied on **unification**: finding values for variables that make two expressions identical. Unifying `parent(ann, Y)` with `parent(ann, bob)` gives `Y = bob`. Unifying `parent(ann, Y)` with `parent(bob, cal)` fails, because `ann` and `bob` are different constants. Unification is what lets one general rule apply to endless specific cases.

## Try it in Prolog

In most languages you write the steps. In **Prolog** you write facts and rules, and the language supplies the reasoning. Save this as `family.pl`:

```prolog
% Facts
parent(ann, bob).
parent(bob, cal).
parent(bob, dee).

% Rules
ancestor(X, Y) :- parent(X, Y).
ancestor(X, Z) :- parent(X, Y), ancestor(Y, Z).

% \+ means "cannot be proved". An underscore means "anyone".
childless(X) :- parent(_, X), \+ parent(X, _).
```

Install [SWI-Prolog](https://www.swi-prolog.org), run `swipl family.pl`, and type queries at the `?-` prompt. Press `;` to ask for the next answer.

```prolog
?- ancestor(ann, cal).
true.

?- ancestor(ann, Who).      % whose ancestor is Ann?
Who = bob ;
Who = cal ;
Who = dee.

?- ancestor(Who, cal).      % who are the ancestors of Cal?
Who = bob ;
Who = ann.

?- childless(Who).
Who = cal ;
Who = dee.

?- parent(ann, zoe).
false.
```

Some Prolog versions print an extra `false` when you ask for more answers and there are none left.

Three things here are worth noticing:

1. **One rule answers several questions.** The second and third queries use the same `ancestor` rule in opposite directions. The rule states a relationship, not a procedure with fixed inputs and outputs.
2. **`false` means "I could not prove it".** Prolog was never told that Zoe is not Ann's child. It uses the [closed-world assumption](01-Symbolic-AI-Foundations.md#what-to-do-about-missing-facts), so what it cannot prove counts as false.
3. **Order matters.** Prolog tries rules from top to bottom, and conditions from left to right. If the second rule began with `ancestor(...)` instead of `parent(...)`, it could call itself forever. The logic would be the same, but the program would not finish. So the ideal of stating only *what* is true is not fully reached.

## Check your understanding

1. A fire alarm should react to each new sensor reading. Forward or backward chaining?
2. A prover is sound but not complete, and it fails to prove your claim. What do you know?
3. In the Prolog program, `childless(ann)` is false, as it should be. But if Ann had no children, it would *still* be false. Why?

<details>
<summary>Answers</summary>

1. Forward. The data arrives first, and you want its consequences.
2. Very little. The claim may still follow, since the prover can miss things. Had it *succeeded*, you could trust the result.
3. The rule begins with `parent(_, X)`, which finds people who are listed as someone's child. Ann is not, so the program does not know her as a person at all. A `person(ann)` fact would fix it.

</details>
