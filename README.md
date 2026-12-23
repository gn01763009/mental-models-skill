# Mental Models Skill

An agent skill for testing assumptions, comparing tradeoffs and finding the next useful experiment. It draws on **70 mental models across 14 disciplines**. The skill and model prompts are written in Traditional Chinese. Ask in English for an English response.

![70 mental models across 14 disciplines, each with a small sketch. Highlighted: Falsifiability, Feedback Loops and Nash Equilibrium, picked for a tower-defense balance question.](assets/catalog.png)

## Install

Clone the repository into a new folder named `mental-models` in your project's skills directory. For a Codex project, run this from the project root:

```sh
git clone https://github.com/gn01763009/mental-models-skill.git .agents/skills/mental-models
```

Start a new session in the project and mention `$mental-models`. For other agents that support the SKILL.md format, copy the whole folder into the agent's skills directory. Keep the reference paths intact. No dependencies or API keys are required by the skill.

## Try it

**Product decision**

> $mental-models We have one week. Should we build more features or recruit users? What evidence would change your recommendation?

**Game design**

> $mental-models 玩家可以花錢防守或送怪賺錢。怎麼測出是否有一種策略總是佔優勢？

**Reusable prompt**

> $mental-models Write a prompt that uses two competing explanations to investigate why viewers watch my demos but rarely try the product.

## How it works

The agent usually picks two to four complementary models. For example, when a demo attracts views but few signups, it can use funnel analysis to locate the drop-off and causal reasoning to distinguish a confusing signup flow from a mismatch in audience. A useful response explains what to observe and how each result changes the decision.

[SKILL.md](SKILL.md) contains the selection rules and response guidance. Each reference contains a short explanation and a prompt for every entry.

| Models | Reference |
| --- | --- |
| 01–15 | [Logic, evidence and decisions](references/evidence.md) |
| 16–25 | [Systems and economics](references/systems.md) |
| 26–35 | [Strategy and product](references/strategy.md) |
| 36–45 | [Psychology and games](references/behavior.md) |
| 46–55 | [Engineering and evolution](references/engineering.md) |
| 56–70 | [Creativity, learning and ethics](references/creative.md) |

The collection mixes formal methods, empirical findings and practical heuristics. Treat analogies as hypotheses and check factual claims against relevant evidence.
