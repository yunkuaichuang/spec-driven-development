# Spec-Driven Development / 规格驱动开发

Write a structured specification before coding, with gated Specify → Plan → Tasks → Implement phases.

写代码前先写结构化规格，按 Specify → Plan → Tasks → Implement 分阶段过门。

## English

### What it is

An agent skill: a reusable instruction set in [`SKILL.md`](SKILL.md) that tells an AI agent how to do this task well, step by step, with explicit boundaries and checks.

### How to use

1. Copy `SKILL.md` into your agent's skills directory (or paste its contents into your agent's instructions).
2. Ask your agent to follow it for the task below.
3. Review the output against the skill's checklist before shipping.

### Example

> Use spec-driven-development to spec a new billing feature before writing code.

## 中文

### 这是什么

一个 agent 技能：[`SKILL.md`](SKILL.md) 里是一套可复用的指令，告诉 AI agent 如何一步步把这件事做好，并写明边界与检查项。

### 怎么用

1. 把 `SKILL.md` 放进你的 agent 技能目录（或把内容粘进 agent 指令）。
2. 让 agent 按它完成下面的任务。
3. 交付前按技能里的检查清单复核产出。

### 示例

> 用 spec-driven-development 先给新计费功能写规格，再开始编码。

## License

MIT — see [`LICENSE`](LICENSE).

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=spec-driven-development).
