[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Reasoning with Rules](02-Reasoning-with-Rules.md) | [Next: Strengths and Limits of Symbolic AI →](04-Strengths-and-Limits-of-Symbolic-AI.md)

# Solvers, Search, and Planning

> **In brief:** Many problems ask "what arrangement fits?" or "what steps get me there?" instead of "what follows?". The methods here explore possibilities, and use knowledge to rule most of them out early.

## What fits? Constraint satisfaction

Suppose you must color a map so that no two neighboring regions share a color. Nothing "follows" from the rules. You are looking for an arrangement that obeys them.

A **constraint satisfaction problem** has variables (the regions), possible values for each (the colors), and constraints between them (neighbors differ). Timetables, Sudoku, and product configuration have the same shape.

The basic method is **backtracking search**, and it is what you would do by hand. Fill in one variable at a time. As soon as something clashes, return to the last choice and try another. This example colors the regions of Australia.

```csharp
string[] regions = ["WA", "NT", "SA", "Q", "NSW", "V", "T"];
string[] colors = ["red", "green", "blue"];

var neighbors = new Dictionary<string, string[]>
{
    ["WA"] = ["NT", "SA"],
    ["NT"] = ["WA", "SA", "Q"],
    ["SA"] = ["WA", "NT", "Q", "NSW", "V"],
    ["Q"] = ["NT", "SA", "NSW"],
    ["NSW"] = ["Q", "SA", "V"],
    ["V"] = ["SA", "NSW"],
    ["T"] = [],
};

var assignment = new Dictionary<string, string>();
int tried = 0;

Console.WriteLine(Solve(0) ? string.Join(", ", assignment) : "no solution");
Console.WriteLine($"choices tried: {tried}");

bool Solve(int index)
{
    if (index == regions.Length) return true;      // every region has a color
    string region = regions[index];

    foreach (string color in colors)
    {
        tried++;
        bool clash = neighbors[region].Any(n => assignment.GetValueOrDefault(n) == color);
        if (clash) continue;                       // prune this whole branch

        assignment[region] = color;
        if (Solve(index + 1)) return true;
        assignment.Remove(region);                 // backtrack
    }
    return false;
}

// Output:
// [WA, red], [NT, green], [SA, blue], [Q, red], [NSW, green], [V, red], [T, red]
// choices tried: 11
```

Seven regions with three colors give 3⁷ = 2,187 complete colorings, yet the search made only 11 attempts. When it rejects red for `NT`, it discards every coloring with that clash in one step, without looking at the other five regions. Discarding a whole group of possibilities at once is called **pruning**.

## Can it be true at all? SAT and SMT solvers

A **SAT solver** answers one question: is there *any* way to set these true-or-false statements that makes the whole formula true? ("SAT" is short for *satisfiability*.) It is constraint satisfaction with only two values, true and false, and very fast tools exist for it.

That sounds limited, but it can also **prove** things, by contradiction. To show that a claim follows, assume that it is *false* and see whether everything can still fit together.

1. We know `red => stop`, and we know `red`.
2. To prove `stop`, add the opposite: `¬stop`.
3. Is there any way to make all three true? `red` must be true. Then the rule forces `stop` to be true. But we said `¬stop`. **Impossible.**
4. The opposite cannot hold, so `stop` follows.

An **SMT solver** extends this beyond true and false to numbers, text, and other data, so it can handle `speed > 50 => fine >= 100`. ("SMT" is *satisfiability modulo theories*.) Z3 is a well-known example, and [Modern Systems](09-Modern-Systems.md) uses it from Python.

> **Going deeper: resolution.** Step 3 can be made fully mechanical. Write the rule as "¬red or stop", which means the same. Combine it with "red": the two red parts cancel, leaving "stop". Combine that with "¬stop", and nothing is left, which signals a contradiction. This canceling step is called **resolution**. It is *refutation-complete*: if a set of statements is contradictory, resolution can find the contradiction. For first-order logic it is combined with [unification](02-Reasoning-with-Rules.md#backward-chaining-from-question-to-facts).

## How hard is this?

- **For true-or-false logic,** an answer always exists and can be found, but it may take very long. SAT is **NP-complete**, and no known method is fast on every input. In practice, solvers handle many large industrial problems, partly because they turn each dead end into a new constraint that rules out similar ones.
- **For first-order logic,** there is a harder limit. If a statement follows, a complete procedure will eventually prove it. If it does *not* follow, the procedure may run forever, and no cleverer algorithm can fix that. The problem is called **semi-decidable**.

This is the [trade-off from page 1](01-Symbolic-AI-Foundations.md#one-idea-said-three-ways) again, and the reason that practical tools use restricted languages.

## What steps lead there? Planning

**Planning** looks for a sequence of actions that reaches a goal. Each action lists its **preconditions** (what must be true first) and its **effects** (what it changes):

```text
Action:         drive(car, A, B)
Preconditions:  at(car, A), road(A, B)
Effects:        at(car, B), not at(car, A)
```

The planner starts from the current situation and tries actions until the goal holds. The trouble is **combinatorial explosion**. With 10 possible actions at each step, there are 10 one-step plans, 100 two-step plans, and a trillion twelve-step plans.

## Heuristic search and planning

To cope with that, the search needs a sense of direction. A **heuristic** is an estimate of how promising a situation is. When you drive to a city in the north, you try the northbound roads first. That is a heuristic: usually helpful, sometimes wrong.

**A\*** ("A star") is the classic algorithm that uses one. It always continues from the option with the lowest value of

$$f(n) = g(n) + h(n)$$

Here $n$ is a situation that the search could continue from, $g(n)$ is the cost already spent to reach it, and $h(n)$ is the estimated cost still to go. In words: *what I have paid, plus what I expect to pay*.

For example, route A has cost 4 km so far with about 3 km to go, so $f = 7$. Route B has cost 2 km with about 8 km to go, so $f = 10$. A* explores A first, though B has been cheaper up to now. If the estimate never exceeds the true remaining cost, A* finds a cheapest route.

> **Remember this for later.** Good heuristics are hard to write by hand. But a heuristic is an *educated guess*, and educated guesses are what neural networks are good at. A bad guess costs time, not correctness, because the search still follows the exact rules. Some of the most successful [neuro-symbolic systems](06-Neuro-Symbolic-Design-Patterns.md) are built on this idea.

## Choosing a method

| Your question | Method |
| --- | --- |
| What follows from this new information? | Forward chaining |
| Is this particular claim true, and why? | Backward chaining |
| Is there any arrangement that satisfies these rules? | Constraint, SAT, or SMT solving |
| What steps lead from here to the goal? | Planning with heuristic search |

The first two methods are on the [previous page](02-Reasoning-with-Rules.md).

## Check your understanding

1. To prove "every order over $100 ships free" from your shop's rules, what would you ask an SMT solver to look for?
2. A planner uses a heuristic that is often wrong. Can the plans that it returns be invalid?

<details>
<summary>Answers</summary>

1. An order over $100 that does *not* ship free. If the solver shows that none can exist, the claim is proved. If it finds one, you have a concrete counterexample.
2. No. The heuristic only affects which options are tried first. Each action must still satisfy its preconditions. The plan may be slower to find, or longer than necessary.

</details>
