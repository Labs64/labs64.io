---
layout: post
title: "AI Coding Agent Guardrails: A Check the Agent Can Edit Is Not a Control"
description: "Prompts and pre-commit hooks guide a coding agent, they don't stop it. A ten-minute Git lab shows why, and how to move the check where it can't be skipped."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/agent-guardrails-hero.png
tags:
  - AI Coding Agents
  - Git
  - CI
  - Branch Protection
  - DevSecOps
  - Code Review
  - labs64-io
sitemap:
  images:
    - url: /img/blog/agent-guardrails-local-vs-server.png
      title: "A local hook compared with a server-side check"
---

You ask a coding agent to fix a bug and tell it that all tests must pass before it commits. You even installed a pre-commit hook to be sure. An hour later the commit is there, the hook never complained, and the tests are red.

Nobody hacked anything. The hook was slow, the agent wanted to finish, and Git has an option for skipping hooks. The agent may well have mentioned it in a summary that nobody read.

This post is about where to put a rule so that it holds when the one doing the work can also change the rule. It is for teams that let coding agents open branches and pull requests, and it applies to tired humans just as well.

**After reading, you will know:**

- the difference between guidance and a control,
- why a local Git hook is guidance, shown in a small lab,
- how to move the check to the server,
- which holes remain in a typical CI setup.

## Guidance and controls

Ask one question about each safeguard: **can the agent get past it alone?**

| Safeguard | Can the agent get past it? |
| --- | --- |
| Rules in the prompt or `AGENTS.md` | Yes, by not following them |
| Pre-commit or pre-push hook | Yes, with `--no-verify` |
| CI check that is only informative | Yes, by merging anyway |
| Required check on the protected branch | Only if it can edit the check |
| Required check and review of CI changes | Not alone |

The first rows are worth having. A good `AGENTS.md` prevents far more mistakes than any gate, because the agent gets it right the first time. It is still a request.

![Two paths to the main branch. With a local hook, the agent's commit goes around the check with the no-verify option and reaches main. With a server-side check, every push passes the check on the server, and a failing one is refused](/img/blog/agent-guardrails-local-vs-server.png "A local hook compared with a server-side check"){:class="blog-center"}

## Lab, part 1: skip the hook

You need Git and a shell. Everything happens in a temporary folder, with a second folder playing the server. Run the blocks in the same **bash** session.

First, a server, a working copy and a hook. To keep it short, the "test suite" is one file that has to say `ok`:

```bash
export GIT_AUTHOR_NAME=demo GIT_AUTHOR_EMAIL=demo@example.com GIT_COMMITTER_NAME=demo GIT_COMMITTER_EMAIL=demo@example.com
lab=$(mktemp -d); cd "$lab"
git init -q --bare -b main server.git
git clone -q server.git work 2>/dev/null; cd work; git checkout -q -B main

# The check: tests must pass. Here a "test" is one file that must say ok.
cat > .git/hooks/pre-commit <<'EOF'
#!/bin/sh
grep -qx ok result.txt || { echo "local hook: tests failed"; exit 1; }
EOF
chmod +x .git/hooks/pre-commit
echo ok > result.txt; git add .; git commit -qm "good"; git push -q origin main
```

Now break the test and commit, first politely and then the way a hurried agent might:

```bash
echo broken > result.txt; git add .
git commit -qm "bad" || echo "-> stopped"
git commit -qm "bad" --no-verify && echo "-> committed anyway"
git push -q origin main && echo "-> pushed to main"
```

```text
local hook: tests failed
-> stopped
-> committed anyway
-> pushed to main
```

The hook did its job, and one option made it irrelevant. This is documented behaviour: the [Git manual](https://git-scm.com/docs/githooks){:target="_blank"}{:rel="noopener nofollow"} says that `pre-commit` "can be bypassed with the `--no-verify` option". The agent could also have edited the hook file, since it lives in a folder the agent can write to.

You could forbid the option in the prompt. Then you'd be back in the first row of the table.

## Lab, part 2: move the check

Put the same rule on the server. A `pre-receive` hook runs there when a push arrives, before the branch changes:

```bash
cat > ../server.git/hooks/pre-receive <<'EOF'
#!/bin/sh
while read old new ref; do
  [ "$ref" = refs/heads/main ] || continue
  [ "$(git show "$new:result.txt" 2>/dev/null)" = ok ] || { echo "server: tests failed"; exit 1; }
done
EOF
chmod +x ../server.git/hooks/pre-receive
echo "still broken" > result.txt; git add .
git commit -qm "bad again" --no-verify
git push -q --no-verify origin main || echo "-> refused"
echo ok > result.txt; git add .; git commit -qm "fixed"
git push -q origin main && echo "-> accepted"
```

You will see output like this:

```text
remote: server: tests failed
 ! [remote rejected] main -> main (pre-receive hook declined)
-> refused
-> accepted
```

`--no-verify` made no difference this time, because it only skips hooks on the client. The broken push was refused, and the repaired one went through.

Notice what changed. The rule is the same and so is the agent. Only the place is different: the check now runs somewhere the agent has no write access to.

## The same thing on GitHub

You rarely write `pre-receive` hooks yourself. On GitHub, a [ruleset](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets){:target="_blank"}{:rel="noopener nofollow"} for the default branch does the job. Three rules matter most:

1. **Require a pull request before merging,** so nothing reaches the branch directly.
2. **Require status checks to pass,** and name the checks.
3. **Block force pushes,** so history can't be replaced afterwards.

You can see which rules apply to a branch with the GitHub CLI. Put in your own repository and branch:

```bash
gh api repos/cli/cli/rules/branches/trunk --jq '.[].type'
```

An empty answer means that no ruleset is active on that branch. Classic branch protection is a separate setting and doesn't show up here.

It is worth running this on every repository you own. A green check mark on a pull request looks the same whether the check is required or not, so it's easy to believe you have a gate when you have a decoration.

## The holes that remain

A required check is a big step. An agent with write access to the repository can still get around it in a few ways.

**It can edit the check.** For ordinary pull requests, CI runs the workflow file from the branch that is being tested. Replace the test command with `echo ok`, and the required check turns green. Protect the files that define the check, such as `.github/workflows/`, with a `CODEOWNERS` entry, and require a review from code owners.

**It can weaken the tests.** Deleting a failing test also makes the suite pass. No setting catches that reliably. Read changes to tests first when you review an agent's pull request.

**It can report the result itself.** GitHub's documentation notes that anyone with write permission can set the state of a status check. You can name a specific GitHub App as the expected source, so a status from anywhere else doesn't count.

**It can be on the bypass list.** Rulesets let you exempt people, teams and apps. If the agent uses your personal account and you are an administrator with an exemption, so is the agent. Give it its own identity with write access and nothing more.

## Trade-offs

- **Server checks are slower.** A hook answers in seconds, CI in minutes. Keep both: the hook for speed, the server for certainty.
- **Reviews cost attention.** If every small change needs an approval, people stop reading. Ask for code owner review on the few paths that define your rules.
- **Emergencies happen.** Keep one human account that can bypass, and look at how often it is used.

## Apply it to your own repositories

1. List the rules you rely on, from the prompt to CI.
2. For each one, ask whether the agent could get past it alone.
3. Pick the two that would hurt most, and move those to the server.
4. Try to break them: open a pull request with a failing test and see whether you can merge it.

Step 4 is the one people skip. It takes five minutes, and it is the only one that tells you whether the gate is real.

## Key takeaways

- **Guidance improves the average, controls limit the worst case.** You want both.
- **A local hook can be skipped with one option.** Treat it as a convenience.
- **Put the check where the agent can't write.**
- **Protect the definition of the check,** not only its result.
- **Test the gate by trying to get a bad change through.**

## Related reading

- [What is a justfile? Every project command in one place](/blog/2027/01/11/what-is-a-justfile/)
