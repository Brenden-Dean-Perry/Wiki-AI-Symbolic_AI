# Symbolic AI and Neuro-Symbolic AI

A guide to AI that reasons with explicit facts and rules, and to the hybrid systems that combine that reasoning with neural networks.

## What it is

Think about how you would explain a traffic law to a friend: *"If the light is red, you must stop."* You used words that stand for things (light, red, stop) and a rule that connects them. Your friend can apply that rule to any intersection, tell you why they stopped, and notice if a second rule contradicts it.

**Symbolic AI** builds intelligence out of that kind of material. Knowledge is written as **symbols** (tokens that stand for things, such as `light` or `red`) arranged into facts and rules, and a program draws conclusions by manipulating them.

**Neural networks** work differently. They hold no readable rules. They store millions or billions of numbers, called **weights**, that are adjusted until the network gives good answers on example data.

**Neuro-symbolic AI** (often shortened to **NeSy**) combines the two, so that a system can both *learn from data* and *reason with explicit knowledge*.

## What problem it solves

Suppose a car must react to a traffic light.

| Approach | What happens | Where it breaks |
| --- | --- | --- |
| Symbolic only | The rule `red => stop` is perfect once someone supplies the fact "the light is red" | Nobody can write reliable rules that turn millions of raw pixels into "the light is red" |
| Neural only | A network maps camera images straight to "brake" or "go" | The traffic law is never stated anywhere, so you cannot read it, check it, or change it directly |
| Neuro-symbolic | A network turns pixels into "red, 97% sure", and a rule turns "red" into "stop" | The rules are only as good as what the network reports. If it mistakes red for green, perfect rules give the wrong answer |

Each half covers a weakness of the other. Much of this wiki is about how to join them, and what can go wrong at the join.

## Why it was created

Symbolic AI came first. From the 1950s, researchers saw that computers could manipulate symbols as well as numbers, and that logic already described how to reason with symbols. That led to theorem provers, planners, and **expert systems** that captured specialists' knowledge as rules. By the late 1980s two problems were clear: writing all the knowledge by hand was too expensive, and the systems failed abruptly outside what had been written.

Neural networks later solved the perception problem by learning from data, but brought their own weaknesses: opaque decisions, a need for lots of data, and no guarantee that an answer obeys a rule. Neuro-symbolic AI is the attempt to keep the strengths of both.

## A first example

This C# program is a tiny symbolic AI. It holds facts and rules, and derives new facts until nothing more follows.

```csharp
var facts = new HashSet<string> { "light is red", "car is moving" };

var rules = new List<Rule>
{
    new("R1", ["light is red"], "must stop"),
    new("R2", ["must stop", "car is moving"], "apply brakes"),
    new("R3", ["light is green"], "may proceed"),
};

bool changed = true;
while (changed)
{
    changed = false;
    foreach (var rule in rules)
    {
        // Fire the rule if every condition is known and the conclusion is new.
        // HashSet.Add returns false when the fact was already there.
        if (rule.If.All(facts.Contains) && facts.Add(rule.Then))
        {
            Console.WriteLine($"{rule.Name}: {string.Join(" AND ", rule.If)} => {rule.Then}");
            changed = true;
        }
    }
}

record Rule(string Name, string[] If, string Then);

// Output:
// R1: light is red => must stop
// R2: must stop AND car is moving => apply brakes
```

Three parts are worth naming, because every symbolic system has them in some form:

1. **The facts** are what the system currently believes.
2. **The rules** are general knowledge. Together with the facts they form the **knowledge base**.
3. **The loop** is the **inference engine**. It knows nothing about traffic. Swap in medical rules and the same loop reasons about medicine.

Notice also what you get for free. The output is an *explanation*: the car braked because of R2, which relied on R1. And notice what is missing: someone had to type `"light is red"`. The program cannot see.

## How to read this wiki

Read the pages in order if the topic is new to you. Each one opens with a short summary, and pages 1 to 9 end with questions to check your understanding.

You need no background in AI. Being able to read a little code helps, but the text around each example explains what it shows, so you can skip the code on a first reading.

| Part | Pages | Level |
| --- | --- | --- |
| Symbolic AI | 1 to 4 | Beginner. Page 3 is a little harder |
| Neuro-symbolic AI | 5, 6, 8, 9 | Intermediate |
| Learning through logic | 7 | Advanced. Uses probability, and explains it as it goes |
| Reference | 10 to 12 | Dip in as needed |

**Symbolic AI**

1. [Symbolic AI Foundations](docs/01-Symbolic-AI-Foundations.md): what symbols are, how knowledge is written down, how a system is designed
2. [Reasoning with Rules](docs/02-Reasoning-with-Rules.md): how conclusions are drawn, with a small Prolog program to run
3. [Solvers, Search, and Planning](docs/03-Solvers-Search-and-Planning.md): how to find an arrangement that fits, or a plan that works
4. [Strengths and Limits of Symbolic AI](docs/04-Strengths-and-Limits-of-Symbolic-AI.md): the pros and cons, and the history that exposed them

**Neuro-symbolic AI**

5. [Neural Networks as the Counterpart](docs/05-Neural-Networks-as-the-Counterpart.md): just enough about neural networks to see why the two fit together
6. [Neuro-Symbolic Design Patterns](docs/06-Neuro-Symbolic-Design-Patterns.md): the ways to connect the halves, and how to choose
7. [Learning Through Logic](docs/07-Learning-Through-Logic.md): how a logical rule can train a neural network, with working code
8. [Strengths and Limits of Neuro-Symbolic AI](docs/08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md): what the combination buys, and its characteristic failure
9. [Modern Systems](docs/09-Modern-Systems.md): language models with solvers, theorem provers, and program search

**Optional and reference**

10. [Related Methods](docs/10-Related-Methods.md): neighboring ideas such as probabilistic logic, rule learning, and knowledge graphs
11. [Choosing an Approach](docs/11-Choosing-an-Approach.md): a decision guide, plus hands-on exercises
12. [Glossary and Further Reading](docs/12-Glossary-and-Further-Reading.md): key terms in one place, and where to go next

**Short on time?** Read this page, then [Design Patterns](docs/06-Neuro-Symbolic-Design-Patterns.md), then [Modern Systems](docs/09-Modern-Systems.md).

**Running the examples.** Reasoning examples are in C# (paste each into the `Program.cs` of a .NET console app). Learning examples are in Python and need `pip install numpy scikit-learn z3-solver`. One section uses Prolog, which is a free download from [swi-prolog.org](https://www.swi-prolog.org).
