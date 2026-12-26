[← Symbolic and Neuro-Symbolic AI](../README.md) | [Previous: Choosing an Approach](11-Choosing-an-Approach.md)

# Glossary and Further Reading

## Glossary

| Term | Meaning | Covered in |
| --- | --- | --- |
| **Abduction** | Reasoning from a result to its likely cause | [2](02-Reasoning-with-Rules.md#three-kinds-of-inference), [7](07-Learning-Through-Logic.md#approach-3-abductive-learning) |
| **Autoformalization** | Translating informal language into a formal language automatically | [9](09-Modern-Systems.md#the-gap-that-remains-did-you-ask-the-right-question) |
| **Backward chaining** | Reasoning from a goal back to facts that support it | [2](02-Reasoning-with-Rules.md#backward-chaining-from-question-to-facts) |
| **Brittleness** | Abrupt failure outside the expected conditions | [4](04-Strengths-and-Limits-of-Symbolic-AI.md#brittleness) |
| **Closed-world assumption** | Treating anything not known to be true as false | [1](01-Symbolic-AI-Foundations.md#what-to-do-about-missing-facts) |
| **Complete** | Able to derive everything that follows | [2](02-Reasoning-with-Rules.md#three-kinds-of-inference) |
| **Constrained decoding** | Blocking invalid tokens while a language model writes | [9](09-Modern-Systems.md#constrained-generation) |
| **Distributed representation** | Meaning spread over many numbers | [5](05-Neural-Networks-as-the-Counterpart.md#distributed-representations) |
| **Embedding** | The list of numbers that represents an item | [5](05-Neural-Networks-as-the-Counterpart.md#distributed-representations) |
| **Expert system** | A program that applies a specialist's knowledge as rules | [4](04-Strengths-and-Limits-of-Symbolic-AI.md#two-systems-that-show-both-sides) |
| **First-order logic** | Logic with objects, their properties, and "for every" or "there is some" | [1](01-Symbolic-AI-Foundations.md#one-idea-said-three-ways) |
| **Forward chaining** | Reasoning from known facts to all their consequences | [2](02-Reasoning-with-Rules.md#forward-chaining-from-facts-to-conclusions) |
| **Fuzzy logic** | Logic in which statements can be partly true | [7](07-Learning-Through-Logic.md#approach-2-fuzzy-logic) |
| **Gradient** | How the loss changes as each weight changes | [5](05-Neural-Networks-as-the-Counterpart.md#learning-in-three-steps-with-numbers) |
| **Heuristic** | An estimate that guides a search | [3](03-Solvers-Search-and-Planning.md#heuristic-search-and-planning) |
| **Inference engine** | The procedure that applies the knowledge | [README](../README.md#a-first-example) |
| **Knowledge base** | The stored facts and rules | [README](../README.md#a-first-example) |
| **Non-monotonic reasoning** | Reasoning in which new facts can withdraw old conclusions | [1](01-Symbolic-AI-Foundations.md#defaults-and-changing-your-mind) |
| **Ontology** | A formal vocabulary of categories and relations | [1](01-Symbolic-AI-Foundations.md#the-main-options) |
| **Posterior** | Beliefs updated to take evidence into account | [7](07-Learning-Through-Logic.md#a-worked-trace-and-the-general-name) |
| **Proof assistant** | A language and tool in which proofs are code, checked by a small kernel | [9](09-Modern-Systems.md#alphaproof-learning-from-a-perfect-judge) |
| **Reasoning shortcut** | Right answers reached through wrongly learned concepts | [8](08-Strengths-and-Limits-of-Neuro-Symbolic-AI.md#the-characteristic-failure-reasoning-shortcuts) |
| **SAT / SMT solver** | Finds values that satisfy a formula, or shows that none exist | [3](03-Solvers-Search-and-Planning.md#can-it-be-true-at-all-sat-and-smt-solvers) |
| **Semantic loss** | A training penalty based on the probability of breaking a rule | [7](07-Learning-Through-Logic.md#semantic-loss-a-rule-as-a-penalty) |
| **Softmax** | Turns scores into probabilities that add up to 1 | [5](05-Neural-Networks-as-the-Counterpart.md#probabilities-as-output) |
| **Sound** | Derives only what truly follows | [2](02-Reasoning-with-Rules.md#three-kinds-of-inference) |
| **Symbol grounding** | Connecting symbols to what they stand for in the world | [4](04-Strengths-and-Limits-of-Symbolic-AI.md#symbol-grounding) |
| **Unification** | Finding variable values that make two expressions identical | [2](02-Reasoning-with-Rules.md#backward-chaining-from-question-to-facts) |
| **Weak supervision** | Learning from indirect labels | [7](07-Learning-Through-Logic.md#the-standard-teaching-problem-adding-digits) |
| **Weighted model counting** | Adding up the weights of all assignments that satisfy a formula | [7](07-Learning-Through-Logic.md#a-worked-trace-and-the-general-name) |

## Further reading

### Good next steps

- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*. The standard textbook. The chapters on logic, search, and planning expand on pages 1 to 4.
- [Symbol Grounding in Neuro-Symbolic AI: A Gentle Introduction to Reasoning Shortcuts](https://arxiv.org/pdf/2510.14538). A tutorial that covers probabilistic, semantic loss, fuzzy, and abductive methods together, and so suits readers of pages 7 and 8.
- [Neuro-Symbolic Artificial Intelligence: A Task-Directed Survey in the Black-Box Models Era](https://arxiv.org/abs/2603.03177) (2026). A recent overview, organized by application.

### Key papers by topic

| Topic | Paper |
| --- | --- |
| Symbols and intelligence | Newell and Simon, "Computer Science as Empirical Inquiry: Symbols and Search" (1976) |
| Symbol grounding | Harnad, "The Symbol Grounding Problem" (1990) |
| Expert systems | [Buchanan and Shortliffe (eds.), *Rule-Based Expert Systems*](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Contents.pdf) (1984) |
| Probabilistic logic with networks | Manhaeve et al., "DeepProbLog: Neural Probabilistic Logic Programming" (2018) |
| Rules as a loss | [Xu et al., "A Semantic Loss Function for Deep Learning with Symbolic Knowledge"](https://proceedings.mlr.press/v80/xu18h.html) (2018) |
| Fuzzy logic with networks | Badreddine et al., "Logic Tensor Networks" (2022) |
| Reasoning shortcuts | [Marconato et al., "Not All Neuro-Symbolic Concepts Are Created Equal"](https://arxiv.org/pdf/2305.19951) (2023) |
| Design patterns | [van Bekkum et al., "Modular Design Patterns for Hybrid Learning and Reasoning Systems"](https://arxiv.org/pdf/2102.11965) (2021) |
| Language models with solvers | [Pan et al., "Logic-LM"](https://arxiv.org/pdf/2305.12295) (2023) |
| Neural guidance for proofs | [Trinh et al., "Solving olympiad geometry without human demonstrations"](https://www.nature.com/articles/s41586-023-06747-5.pdf) (2024) |

### Tools to try

| Tool | Use it for |
| --- | --- |
| SWI-Prolog | Learning logic programming and backward chaining |
| clingo | Answer set programming: rules with defaults and exceptions |
| Z3 | SMT solving from Python, C#, and other languages |
| Lean | Writing machine-checked proofs |
| DeepProbLog, Scallop | Neuro-symbolic learning with probabilistic logic |
