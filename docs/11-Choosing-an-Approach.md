[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Related Methods](10-Related-Methods.md) | [Next: Glossary and Further Reading →](12-Glossary-and-Further-Reading.md)

# Choosing an Approach

> **In brief:** Use symbolic AI alone when the rules are known and the data is tidy, machine learning alone when you cannot state the rules, and a hybrid when you can name the weakness it repairs.

*Optional.* A decision guide, followed by exercises.

## Start with the simplest thing that works

A hybrid system costs more to build and maintain than either half. Use one when you can point to the specific weakness that it repairs.

```mermaid
flowchart TD
    A{Can you state<br/>any exact rules?} -->|No| N[Machine learning alone]
    A -->|Yes| B{Do you also need something<br/>that must be learned?}
    B -->|"No: tidy data, known rules"| S[Symbolic AI alone]
    B -->|Yes| D{Must the rules hold<br/>on every answer?}
    D -->|"No, but they help"| T[Pattern D:<br/>rules in training]
    D -->|Yes| C{What is the<br/>hard part?}
    C -->|"Reading messy input"| P[Pattern A:<br/>perceive, then reason]
    C -->|"Finding an answer<br/>that can be checked"| V[Pattern B:<br/>propose, then check]
    C -->|"Exploring too<br/>many options"| W[Pattern C:<br/>guide the search]
```

| Situation | Reasonable choice | Why |
| --- | --- | --- |
| Validating tax forms | Symbolic | Structured input, exact rules |
| Tagging holiday photos | Neural | No rules to state, and errors are cheap |
| Scheduling hospital shifts | Constraint solver | Hard legal limits, structured data |
| Checking contracts against a policy | Pattern A, with human review | Messy text, exact policy |
| Generating database queries | Pattern B | A query can be parsed, checked, and run safely on test data |
| Recognizing defects with few labels | Pattern D | Known constraints stretch scarce data |

## Questions to ask about any "neuro-symbolic" claim

1. **What exactly is symbolic?** An explicit knowledge base, a checker, or just text output?
2. **When do the rules apply?** During training only, or on every answer?
3. **Where do the symbols come from**, and was their accuracy measured on its own?
4. **Who wrote the rules**, and what happens when they are incomplete?
5. **What is the baseline?** Was the purely neural version given the same knowledge?
6. **How does cost grow** with more rules and more objects?

## Exercises

They run from easy to open-ended. The first four build on code in this wiki.

1. **Add a rule.** Extend the [README example](../README.md#a-first-example) with an emergency vehicle that may pass a red light.

   <details>
   <summary>What to look for</summary>

   Adding a rule that concludes "may proceed" leaves "must stop" in place as well, so the system now believes both. A new fact cannot withdraw an old conclusion. This is the need for [non-monotonic reasoning](01-Symbolic-AI-Foundations.md#defaults-and-changing-your-mind).

   </details>

2. **Extend the family.** Add `sibling(X, Y)` to the [Prolog program](02-Reasoning-with-Rules.md#try-it-in-prolog). Is Cal his own sibling?

   <details>
   <summary>Answer</summary>

   With `sibling(X, Y) :- parent(P, X), parent(P, Y).`, yes, because nothing says that `X` and `Y` must differ. Adding `, X \= Y` at the end fixes it. Rules say exactly what you wrote, not what you meant.

   </details>

3. **Change the knowledge.** In the [digit addition code](07-Learning-Through-Logic.md#working-code), replace addition with multiplication. Any pair with a 0 says nothing about the other digit. Predict first: will accuracy collapse?

   <details>
   <summary>Hint and result</summary>

   Products go up to 81, so the first dimension of `consistent` needs 82 entries. Accuracy stays at about 92%, because the pairs without a 0 carry enough information.

   </details>

4. **Break a shortcut.** In the [XOR example](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md#see-it-happen), also train on a few labeled digits at each step. How many labels do you need before every run learns the right concepts?

   <details>
   <summary>Result</summary>

   One is enough here. The network had already learned to separate the two groups, and lacked only which was which. Real systems have many more concepts, and more ways to confuse them.

   </details>

5. **Audit a shortcut on paper.** A system learns `cat` and `dog` from photo pairs labeled only "same animal" or "different animals". Can it learn which is which?

   <details>
   <summary>Answer</summary>

   No. Swapping the two names changes no label. It is XOR in disguise. It can learn to *separate* the two groups, but not to name them.

   </details>

6. **Design a system.** Pick a process that you know well, and apply the [five-step design procedure](06-Neuro-Symbolic-Design-Patterns.md#a-design-procedure). Spend most of your time on step 2, the boundary symbols.
