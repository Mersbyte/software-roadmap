# Software Roadmap — a Claude Skill

**Get a personal, realistic roadmap to learn software — even if you know nothing yet.**

Claude interviews you first (your goal, time, budget, country, level, how you like to learn), researches real job listings and resources, and then builds a step-by-step roadmap made for you. Works in any language: Claude answers in the language you write in.

## What it does

1. **You choose a test**
   - **Detailed test (recommended):** ~25–35 questions, ~10–15 minutes, much more personal result
   - **Short test:** 8 questions, ~3 minutes
2. **Claude asks questions in small rounds:** goal, deadline, hours per week, budget (free / one-time / monthly), country and target country, current level, English, math, learning style, past attempts, and field-specific questions (e.g. red team vs blue team for cyber security).
3. **Claude researches:** real job listings and junior salaries in your country, your dream company's tech stack, current prices and the best free or paid resources for your budget.
4. **You get a roadmap** with phases, a project at the end of each phase, a "did you pass?" checklist, a weekly schedule, what to do when you're stuck, and your first week's steps.

Fields covered: web, mobile, games, AI / data, cyber security, electronics / embedded, and "I don't know yet" (it helps you explore first).

## Why this one?

There are many roadmap generators. Most ask for a topic and give you a generic plan. This one is different:

- **It interviews you first.** Not just "what do you want to learn", but your budget (free, one-time or monthly), your country and where you want to work, your work permit if you live abroad, how many hours you really have, and why you quit last time.
- **It checks the real job market.** Claude searches current job listings and junior salaries in your country, so the plan teaches what employers there actually ask for.
- **It's honest.** If you think you'll be job-ready in one month, it tells you how long it really takes, with numbers, and gives you a goal you can actually reach.
- **It's built to keep you going.** Every phase ends with a small project and a checklist. You get a routine for when you're stuck and a weekly check-in, because most self-taught learners quit around month two.
- **It's not selling anything.** It isn't tied to any course platform. It recommends the best free resources, or the best paid ones that fit your budget.
- **It works for zero knowledge, in any language.** Technical terms are explained the first time they appear.

## Install

### Claude app: add from GitHub (easiest)

1. In Claude, open **Plugins** (or **Customize → Plugins**).
2. Click **Add → Add marketplace** and paste: `https://github.com/Mersbyte/software-roadmap`
3. Add the **Software Roadmap** plugin from that marketplace.

### Claude app: upload a ZIP

1. Download this repo: **Code → Download ZIP**.
2. In Claude, open **Plugins** and click **Add → Upload plugin**, then select the ZIP.

### Claude Code

```bash
claude plugin marketplace add Mersbyte/software-roadmap
claude plugin install software-roadmap@software-roadmap
```

## Data

This plugin contains only instructions for Claude. It sends no data anywhere by itself and stores nothing. Claude may use its own web search to look up job listings, salaries and learning resources for your country. Personal questions (age, country, income goals) are optional.

## Use

Just start a chat and say something like:

> I want a roadmap to learn programming.

> I want to become a cyber security specialist, help me plan.

Claude will ask whether you want the detailed or the short test, and start.

## Contributing

Ideas for better questions, new fields or better resources are welcome. Open an issue or a pull request.
