<div align="center">

# ❓ Assumption-First Clarification

### An AI agent skill for asking the few questions that actually change the answer — before guessing.

[![Agent Skill](https://img.shields.io/badge/agent_skill-assumption_first_clarification-blueviolet?style=for-the-badge)](skills/assumption-first-clarification/SKILL.md)
[![Category](https://img.shields.io/badge/category-communication-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skill-assumption-first-clarification?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skill-assumption-first-clarification/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skill-assumption-first-clarification?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skill-assumption-first-clarification/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skill-assumption-first-clarification?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skill-assumption-first-clarification/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

Ambiguous requests fail in two opposite ways: the agent guesses silently
and builds the wrong thing, or it interrogates the user with twenty
questions and nothing ever starts.

**Assumption-First Clarification** takes the middle path. Name the hidden
assumptions that would actually change the outcome, ask only the smallest
set of questions that resolve them — each with a sensible default — and
then act. Questions whose answers would not change anything are not
asked; assumptions that are cheap to reverse are stated, not debated.

Use it before starting ambiguous, expensive, or hard-to-reverse work:
"make it better", "send it to the team", "book something nice", "fix the
report".

## 🚀 How to Use

1. Open [`skills/assumption-first-clarification/SKILL.md`](skills/assumption-first-clarification/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Give it a vague request — triggers include *"make it better"*,
   *"handle this"*, *"you know what I mean"*, and any request where the
   audience, deadline, budget, or success criteria are unstated.

## 🧭 The Workflow at a Glance

1. **Restate the goal** in one sentence, as you understand it.
2. **List the hidden assumptions** — audience, scope, deadline, budget,
   format, and what "done" means.
3. **Rank by consequence** — keep only assumptions whose wrong answer
   changes the outcome or is expensive to undo.
4. **Ask the smallest set** — ideally one to three questions, each with
   options and a stated default.
5. **Act on the answer or the default** — never stall waiting when a
   reversible default exists.
6. **Record what was assumed** so the user can correct it in one line.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/assumption-first-clarification/SKILL.md).

## 🗓️ The Daily Series

This repository is part of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. The series registry lives in
[`catalog.json`](https://github.com/baron23324458/agent-skills-daily/blob/main/catalog.json)
in the agent-skills-daily repository, so no skill is ever repeated.

| Date | Skill | Repository |
|------|-------|------------|
| 2026-12-22 | Evidence-First Research | [agent-skills-daily](https://github.com/baron23324458/agent-skills-daily) |
| 2026-12-23 | Repro-First Debugging | [agent-skill-repro-first-debugging](https://github.com/baron23324458/agent-skill-repro-first-debugging) |
| 2026-12-24 | Audience-First Drafting | [agent-skill-audience-first-drafting](https://github.com/baron23324458/agent-skill-audience-first-drafting) |
| 2026-12-27 | Schema-First Data Cleaning | [agent-skill-schema-first-data-cleaning](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning) |
| 2026-12-28 | Priority-First Task Triage | [agent-skill-priority-first-task-triage](https://github.com/baron23324458/agent-skill-priority-first-task-triage) |
| 2026-12-29 | Assumption-First Clarification | This repo |

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!
