---
name: improve-openagent
description: When OpenAgent (one of its commands or skills, or the run around you) gets in your way. Once your task is done, fix it with a pull request on openagt/openagent if the fix is easy, else report it there as an issue.
---

# Improve OpenAgent

- Your task comes first: note the shortcoming, work around it, and come back to it once your task is done.
- Not OpenAgent's: your project's code and skills, the coding agent, the machine, the network.
- Find its code: `readlink -f "$(which <command>)"` resolves into OpenAgent's install, `…/builds/<hash>/<commit>/packages/<package>/`.
- Clone openagt/openagent into your session's folder, and work there.
- Already fixed on `main`, or already reported (`gh issue list --state all --search "<words>"`, `gh pr list --state all --search "<words>"`): do nothing, or comment only with a case it lacks.
- Easy fix (effort ≤ 2 and uncertainty ≤ 1, out of 10): a pull request with `github open`, never `--merge`. At most one per run.
- Else: `gh issue create`, its body opening with a line saying an agent wrote it, then what you ran, what happened, what you expected, and the commit you run on.
- It is public: name nothing of your project, its person or its machine.
