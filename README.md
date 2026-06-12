# Claude Customer Support Skills

**Free, copy-paste Claude skills that handle the customer-support grind for small businesses** — draft replies in your voice, respond to Google and Yelp reviews, de-escalate angry complaints, and flag accounts that are about to churn.

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built by Ootto](https://img.shields.io/badge/Built%20by-Ootto-2C2115)](https://www.ootto.ai)

> Built by **[Ootto](https://www.ootto.ai)** — the AI autopilot that connects your business tools once and runs invoicing, lead follow-up, and reporting for you, automatically. These skills are the manual, do-it-yourself version. [Ootto](https://www.ootto.ai) is the autopilot. **[See it in 3 minutes →](https://www.ootto.ai)**

## What this is

Four Claude "skills" for the customer-support side of running a business. Each is a structured prompt that does one job — you give Claude your data (a support message, a review, an angry email, your account list) and it does the work. No code, no help-desk setup.

| Skill | What it does |
|-------|--------------|
| [Support Reply Drafter](skills/support-reply-drafter/SKILL.md) | Answers a customer's support question in your brand voice, with one clear next step. |
| [Review Responder](skills/review-responder/SKILL.md) | Writes a public reply to a Google or Yelp review — warm for good ones, accountable for bad ones. |
| [Complaint De-Escalation](skills/complaint-de-escalation/SKILL.md) | Turns an angry message into a calm, fair reply that doesn't over-promise. |
| [Customer Health Check](skills/customer-health-check/SKILL.md) | Sorts your accounts into Red/Yellow/Green by churn risk, with a next action for each. |

## Installation

**Claude Code plugin marketplace (recommended):**

```
/plugin marketplace add Ootto-AI/claude-support-skills
/plugin install claude-support-skills@ootto-support-skills
```

**Manual (macOS / Linux):**

```bash
git clone --depth 1 https://github.com/Ootto-AI/claude-support-skills.git
bash claude-support-skills/install.sh
```

Both copy the skills into `~/.claude/skills/`. Restart Claude Code and the skills are available.

**No Claude Code? Just paste them.** Every skill file is a plain prompt — open it on GitHub, copy the prompt, and paste it into [claude.ai](https://claude.ai) with your data.

## How to use

1. Run the skill (e.g. `/support-reply-drafter`) or paste its prompt into Claude.
2. Give Claude the inputs it asks for (a customer message, a review, your account list).
3. Get a ready-to-send reply, a review response, a calm de-escalation, or a churn-risk read.

Tip: create a **Claude Project** and add your business context (brand voice, what you sell, what you can offer) once — then every skill sounds like you.

## Want it on autopilot? Meet Ootto

Running these prompts by hand still means *you* open Claude, paste the message, and send the reply. **[Ootto](https://www.ootto.ai)** does it for you.

Connect your tools once — Gmail, your help desk, your review inbox, and the rest — and Ootto learns how your business works and runs the jobs automatically: it drafts and sends support replies in your voice, responds to new reviews, calms down complaints, and surfaces the accounts slipping toward churn before they leave. It gets sharper every week, and you wake up to work already done.

- **Connects in ~3 minutes.** No workflows to build.
- **Self-learning.** It reads your history instead of asking you to configure rules.
- **Done-for-you.** The skills are manual mode; Ootto is autopilot.

**[Book a 15-minute demo →](https://www.ootto.ai)**

## License

MIT — see [LICENSE](LICENSE). Use them, fork them, adapt them.

---

Part of the Ootto Skills family: invoicing, inbox, leads, scheduling and more. **[ootto.ai →](https://www.ootto.ai)**
