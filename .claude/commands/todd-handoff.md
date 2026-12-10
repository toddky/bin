---
description: Ends a session cleanly so the next agent can pick up the work. Shuts down subagents and monitors, writes a .todd proposal with rule and skill-update proposals, and writes a dated handoff file at the repo root.
disable-model-invocation: true
argument-hint: [task name or note for the next agent]
---

Hand off this session's work to the next agent. Do the steps in order, because the handoff file records what the earlier steps did.

## Rules

- Commit nothing, and edit no rule or skill file. This command only proposes changes.
- Never stop, kill, or delete anything this session did not start.
- `<task>` is a short kebab-case name for the task this session worked on. Take it from the first word of the arguments if one is given, otherwise from the session's goal.
- Dates are `YYYY-MM-DD` in local time.

## Steps

1. **Shut down what this session started.**
   - Collect every subagent's result, then kill it.
   - Stop every monitor.
   - Remove the session's own `mktemp -d` dirs, each by its exact path.
   - Leave LSF jobs, worktrees and open merge requests running, and note each one for the handoff with why it is still there.
2. **Write the proposal** to `~/bin/.todd/PROPOSAL-YYYY-MM-DD-<task>.md`. If that name exists, add `-2`, `-3` and so on. Never add to or overwrite another proposal file. Skip the file when there is nothing to propose, and say so in the handoff.
   - **Rule proposals:** follow "Proposing rule changes" in the `todd` skill for every correction or rule gap this session showed. Check the target `.todd` file and every open `PROPOSAL-*.md` for rule ids already taken. Rule text leaves out internal names, because it ends up in a public repo.
   - **Skill-update proposals:** follow `/skill-update` for every skill that fell short this session. For each, give the resolved skill path, what went wrong, and the exact text to add, change or remove. Do not edit the skill.
3. **Write the handoff** to `HANDOFF-YYYY-MM-DD-<task>.md` at the root of the repo the session worked in (`git rev-parse --show-toplevel`). Outside a repo, use the current directory. If that name exists, add `-2`, `-3` and so on. Leave earlier handoff files alone; the next agent can read them for history. Use the template below. Keep every section, and write "None" in an empty one, so the next agent can tell an empty section from a forgotten one.
4. **Reply** with the paths of the files written and a three-line summary.

## Handoff template

```markdown
# Handoff YYYY-MM-DD HH:MM: <task>

Session: <name or id>, model <model>. Repo: <root>, branch <branch> at <short sha>.

## Goal
What the user asked for, in one or two sentences.

## Done
- <repo> `<sha>` <subject> (pushed or not pushed)

## Next Steps
1. <item>: where it stands, and the next concrete step.

## What Not To Do
- <approach>: tried or ruled out, and why. Include every "don't" the user said this session.

## Waiting On The User
1. <decision>: the options, their tradeoffs, and a recommendation.

## Assumptions To Check
- <assumption>: how to undo it.

## Left Running
- <LSF job, worktree, merge request, or other outside state>: why it is still there.

## How To Resume
- Load: <skills>
- Read: <files, earlier handoffs>
- First command: <command>

## Proposals
- `~/bin/.todd/PROPOSAL-YYYY-MM-DD-<task>.md`: one line each on the rule and skill-update proposals in it.
```

## User input

$ARGUMENTS
