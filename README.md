# Build Continuously

A skill for [Claude Code](https://code.claude.com/docs). Give Claude a task and go away. When you come back, the work is complete and Claude shows you the proof.

```
/build-continuously Add a dark mode switch to the settings page.
```

## The problem

An AI coding agent stops often. It asks if it can continue. It asks you to confirm the plan. It tells you the work is complete, but it did not run the tests. On a long task it forgets the decisions it made an hour ago.

You wanted to give it the task and do something else.

## What this skill does

Build Continuously is one file of instructions. It tells Claude how to work when you are not there.

- **Claude makes the decisions.** It selects the simple, reversible option, writes the reason in a log, and continues. It does not stop to ask small questions.
- **Claude proves the result.** Before it starts, it writes a list of checks. The work is complete only when each check passes: tests, a build, a screenshot of the real page. "It should work" is not accepted.
- **Claude does not forget.** It keeps a plan, a log and a handoff note in your project. After a long session it reads them and continues from the correct step.
- **Claude builds only what you need.** The skill tells it to reuse existing code and write the smallest solution. Extra ideas go on a "Later" list.
- **A second reviewer checks the work.** A reviewer with no earlier context reads the changes. Claude corrects each confirmed problem.
- **Each error becomes a check.** If an error can occur again, Claude adds a type, a lint rule or a test that prevents it. The review repeats until it finds no important problem, or three times at most.
- **Claude uses tokens carefully.** A cheaper model does the simple work. The strong model does the design and the review. Claude searches before it reads, and it stops when the checks pass.

## What a run looks like

1. You type `/build-continuously` and your task.
2. Claude writes a short plan and the checks that define "done".
3. Claude does the work. It records each decision in a log.
4. Claude runs the checks and the review.
5. Claude gives you a report: what it built, the evidence for each check, the decisions you can change, and what is not done.

You read one report at the end. You do not answer questions during the work.

## Safety limits

Claude stops and asks you in these four conditions only:

- The task needs a password, an account or a payment that you did not supply.
- The task needs an action that you cannot undo or that other persons can see: push, deploy, publish, send, delete data outside the project, or spend money.
- A requirement is unclear, and an incorrect guess loses most of the work.
- Three different approaches failed.

Before it stops, Claude completes all the work that does not depend on the problem. Then it asks all its questions at one time.

In a git project, Claude works on a new branch and makes local commits. It does not push, merge or deploy.

## Install

You need [Claude Code](https://code.claude.com/docs) and [git](https://git-scm.com/downloads).

**Mac or Linux.** Open a terminal and run:

```bash
git clone https://github.com/WilliamEbong/build-continuously ~/.claude/skills/build-continuously
```

**Windows.** Open PowerShell and run:

```powershell
git clone https://github.com/WilliamEbong/build-continuously "$HOME\.claude\skills\build-continuously"
```

Then start Claude Code again. The skill is ready.

**No git?** Download [SKILL.md](SKILL.md). Put it in a new folder with this path: `.claude/skills/build-continuously/` in your home folder.

To get a newer version later, run `git pull` in that folder.

## Use it

Open your project in Claude Code and type:

```
/build-continuously <your task>
```

You can also use your own words. Claude loads the skill when you say "build this autonomously", "do it all yourself", or "come back to me when it is done".

Give a good task. Say what you want and how you will know it works:

```
/build-continuously Add password reset by email. A user must be able to request a link,
open it, and set a new password. Old links must stop working after one hour.
```

## Files it writes in your project

| File | What it contains |
|---|---|
| `BUILD-PLAN.md` | The goal, the checks, the steps and their status, the review checklist, the "Later" list |
| `SESSION-LOG.md` | One line for each action, decision and failure, with the reason |
| `HANDOFF.md` | The current state and the next step, for a new session |

If Claude loses its place, tell it: "Read BUILD-PLAN, SESSION-LOG and HANDOFF, then continue."

## Recommended tools

The skill works with no other tools. Each step tells Claude what to do by hand.

The six tools below are recommended. Each one does a step better than Claude does it by hand. Install them one at a time. Start with the first two.

Lines that start with `/` are commands for Claude Code. Type them in Claude Code, one line at a time. The other lines are commands for your terminal.

### 1. ponytail: the smallest solution

[ponytail](https://github.com/DietrichGebert/ponytail) stops Claude when it starts to build too much.

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

### 2. superpowers: debugging, tests and verification

[superpowers](https://github.com/obra/superpowers) contains the three skills that this skill recommends: `systematic-debugging`, `test-driven-development` and `verification-before-completion`.

```
/plugin install superpowers@claude-plugins-official
```

### 3. Playwright MCP: Claude looks at the real page

[Playwright MCP](https://github.com/microsoft/playwright-mcp) gives Claude a browser. Claude opens your page, takes a screenshot and reads the console. Install it if you build websites or apps. It needs Node.js 20 or newer.

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

### 4. Context7: current documentation

[Context7](https://github.com/upstash/context7) gives Claude the current documentation for a library. Claude then does not guess from old memory.

```
/plugin marketplace add upstash/context7
/plugin install context7@context7-marketplace
```

Start Claude Code again, type `/mcp`, select Context7 and sign in.

### 5. Codex plugin: a second opinion from a different model

[The Codex plugin](https://github.com/openai/codex-plugin-cc) lets a model from a different company review the work. A different model finds errors that Claude does not see in its own work. You need an OpenAI account.

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
```

Start Claude Code again. Then type `/codex:setup` and obey the steps it shows.

### 6. Spec Kit: a written specification for large builds

[GitHub Spec Kit](https://github.com/github/spec-kit) makes Claude write the requirements, a plan and a task list before it writes code. Use it for a new app or a large feature. It needs Python 3.11 or newer and [uv](https://docs.astral.sh/uv/).

```bash
uv tool install specify-cli
specify init my-project --integration claude
```

The second command makes a new project folder with the name `my-project`. Use your own name.

## Questions

**Does it work for tasks that are not code?**
Yes. For research, a document or a setup, the checks change. Claude compares each claim with its source, or runs the thing it installed.

**Can it break my project?**
In a git project, all changes are on a new branch, in small commits. You can undo each step. Claude does not push or deploy.

**How long can a run be?**
There is no fixed limit. The three files keep the work in order through long sessions. If your plan has a usage limit, the run stops at the limit. Tell Claude to read the three files and continue.

**Does it work with other agents?**
It is written for Claude Code. `SKILL.md` is plain text, so you can try it in an agent that reads skill files.

## Licence

[MIT](LICENSE). Use it, change it and share it.
