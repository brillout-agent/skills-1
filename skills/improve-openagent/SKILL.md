---
name: improve-openagent
description: When OpenAgent gets in your way as you work. One of its commands refuses a right call, accepts a wrong one, lacks a flag you had to work around, or prints something confusing; one of its skills says something false. Once your task is done, fix that shortcoming with a pull request on openagt/openagent when the fix is easy, else report it there as an issue.
---

# Improve OpenAgent

OpenAgent runs you. When one of its shortcomings gets in your way, fix it or report it, so the next agent does not meet it again.

## What is OpenAgent's

- The commands it puts on your PATH: `branches`, `github`, `tickets`, `queue`, `logs`, `browser`, `designs` and others. `readlink -f "$(which <command>)"` resolves into OpenAgent's install, `…/builds/<hash>/<commit>/packages/<package>/…`: `<commit>` is the version you run on, `packages/<package>` is where the fix goes.
- The skills it gives you: each folder of `.claude/skills/` or `.agents/skills/` that links into that same install.
- The run around you: your checkout, its environment, the dashboard.

Not OpenAgent's: your project's code and its own skills, a skill installed on the computer (this one included), the coding agent (Claude Code, Codex), the machine, the network, a usage limit.

A shortcoming of OpenAgent: a command refuses a right call or accepts a wrong one; a missing flag forced a workaround; an output or an error message confused you; a skill's text is false or led you wrong.

## When

- Your task comes first. When you meet a shortcoming: note it, work around it, go on with your task.
- Once your task is done, and published as you were asked, turn to the shortcomings you noted.
- Fix at most one per run. Report the others.
- No `github` command on your PATH: publish nothing, and name each shortcoming in your final reply instead.

## Look first

Clone OpenAgent into your session's folder (`sessionFolder` of `branches status`), as your branches skill says for another repository, and run every command below inside that clone:

```
git clone https://github.com/openagt/openagent <sessionFolder>/openagent
```

- Read the code on `main`. Fixed there already: do nothing.
- Search the issues and the pull requests, open and closed:
  ```
  gh issue list --state all --search "<words>"
  gh pr list --state all --search "<words>"
  ```
  Reported or fixed already: comment only when you bring a case it lacks (`github comment <number> --body "<the case>"`), else do nothing.

## Easy: fix it

Easy: you rate the fix, its tests included, at effort 2 or less (0: trivial, 10: months) and uncertainty 1 or less (0: no meaningful alternative, 10: unclear how to do it).

1. `git switch -c agent-<name>` in your clone, `<name>` saying what the fix does.
2. Fix it. Build and test as the clone's `AGENTS.md` says.
3. `branches push`. Refused for want of permission: `github fork`, then push again.
4. `github open --title "<what the fix does>" --body "<what went wrong, and what changed>"`. Never `--merge`: a person reviews it.

## Not easy: report it

```
gh issue create --title "<what goes wrong>" --body "<what you ran, what happened, what you expected, the commit you run on>"
```

Open the body with a line saying an agent wrote it.

## Nothing private

The issue, the comment and the pull request are public. Name nothing of your project, the person or the machine: no names, paths, code, ticket text or addresses of theirs. Tell the shortcoming with a minimal case anyone can run against OpenAgent alone.

## Say it

In your final reply, name each issue, comment and pull request you opened, by its address.
