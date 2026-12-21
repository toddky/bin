---
name: todd
description: Todd's coding, review, and writing rules. Load before a code review, a devil's advocate pass, or checking an agent's work for reward hacking, or a security audit or a search for vulnerabilities; before building or changing an AI agent flow (prompts, agent loops, evals, test harnesses an agent runs against); before writing or editing Bash, Python, Go, Ruby, or JavaScript; and before writing a document, a spec, requirements, a repo layout, or any text other people will read (commit messages, Slack, PR comments). Also load when the user asks for a "todd review" or says to run todd on an MR, PR, branch, or diff, which means a code review plus a devil's advocate pass. Also load when the user asks to "fork and write a .todd proposal" or before proposing changes to these rules, the `.todd` files, or this skill.
---

# Todd's rules

The rules live in `references/`, a symlink to `~/bin/.todd`. Read the files for the task before starting, and follow them over your defaults.

These files are also where a general lesson goes. When a skill falls short and the lesson is about how to write, review, or check code or prose, the fix belongs in the matching file here, even when another skill was running. A lesson about one tool, repo, or workflow belongs in that tool's skill.

## Proposing rule changes

When the user says "fork and write a .todd proposal":

1. Dump the conversation history to a file using `/dump <path>` or `/save-file <path>.json`. Always place the dump file in a directory created via `mktemp -d`.
2. Spawn a subagent (`interactive_subagent` or `delegate`) passing the dump file path in the prompt.
3. The subagent reviews the conversation dump, identifies the rule gap or lesson learned, and executes the rule proposal steps below.
4. The subagent writes `~/bin/.todd/PROPOSAL-YYYY-MM-DD-<topic>.md` and reports back a concise summary to the parent.

When asked to propose changes to these rules, the `.todd` files, or this skill:

1. Before giving a rule an id, check the target file and every open `PROPOSAL-*.md` for ids already taken, and use the next free one.
2. Write the proposal to a new file, `~/bin/.todd/PROPOSAL-YYYY-MM-DD-<topic>.md`, where `<topic>` is a short kebab-case name for where the findings came from, such as `PROPOSAL-2026-12-09-agent-hooks-review-loop.md`. Pick a name no existing `PROPOSAL-*.md` uses, and never add to or overwrite another proposal file. Don't edit the rules themselves.
3. Use this format: a title that says where the findings came from; a table of what was seen and how often; paste-ready text under one heading per target file and section; then the findings the current rules already cover.
4. State each rule in one or two plain sentences. If those sentences don't make sense to someone who never saw the session, it shouldn't be a rule.
5. Leave out a lesson that is common sense, or that fits only one job. Put a one-job lesson in that job's skill.
6. Sort each lesson by where it belongs: an existing rule file, an existing skill, or neither. For a lesson with no home, say whether a new rule file or a new skill is needed, and why. "No new skill needed" is a valid answer; write it down too.
7. Put a new rule file or skill under its own heading, "New file: <name>" or "New skill: <topic>", after the changes to existing files. Give the full text of a new file, or the description line and an outline of a new skill. Don't create either one. Say how many projects and runs the evidence came from, and propose only as wide as that.
8. Leave out internal repo names, MR numbers, hostnames, paths, and people's names, since `~/bin` is public.
9. Whenever you list proposed changes, in the proposal file or in a reply, order them from most to least important, and say in a few words why the first one leads. Judge importance by how often the problem would come up and how much it costs when it does. The user picks from the top and stops when the rest aren't worth it, so a list in file order hides the best change.

## Writing a rule

- Give each rule one home. Other files point to it by ID.
- A "Why" gives one reason, and doesn't repeat the rule (HM-C4, HM-C5).
- A language file holds only that language's mechanics. Rules for every language stay in `CODE_REVIEW.md`.
- An intro doesn't list what the section table below it lists.

## Review shortcut

A "todd review", `/todd review <target>`, or `/todd` with only a target, where the target is an MR, PR, branch, commit, or diff, means run two passes on that change.

With no target named, pick the change this conversation produced or was given: an MR or PR link the user shared, else the commits and uncommitted edits made in this session.
If more than one fits, list them as a numbered list, recommend the most recent, and wait for the user to confirm. If none fits, ask what to review.

Run each pass in its own subagent, both at once, so neither pass sees the other's conclusions:

1. Code review: tell it the target and to read and follow `references/CODE_REVIEW.md` and the language file for each changed language. If the change touches a web page's text, layout, tables, item lists, icons, colors, buttons, or times, tell it to read and follow `references/HTML.md` too. If one user's action in the change can reach another user, as in a service with accounts, roles, or rooms or a tool whose users share files, tell it to read and follow `references/SECURITY.md` too. If the change has a description, tell it to check that each factual claim in it names a source, per `references/MESSAGES.md` MSG-D1.
2. Devil's advocate: tell it the target and to read and follow `references/DEVILS_ADVOCATE.md`.

Give each subagent the full path to `references/` and the goal of the change, not your own opinion of it.
Give each subagent its own throwaway worktree (`git worktree add --detach <path> <head>`), removed after the round, so it can run the code without touching the author's checkout. Have it write its full report to a file there.
A reviewer often ends a turn on a progress line; if no report file exists, tell it to finish instead of taking the progress line as the report. If a model refuses a defensive check, rerun that pass on another model and say so.
When the two passes contradict each other on a fact, settle it before reporting: run the command or read the line that decides it, report the answer with its evidence, and say which pass was wrong. Never report both claims.
Report the code review findings first, then the devil's advocate verdict. Report only: do not edit files, post comments, or commit unless asked.

## Looping until /todd passes

"Keep going until /todd passes", "until you pass /todd", or "yes" to a question about fixing review findings means a loop, not one round:

1. Fix every finding from both passes: blocking and recommended, 🔴 and 🟡 alike. A finding is not optional because a reviewer called it recommended.
2. Commit, push, and wait for the pipeline to pass. Before the next round, rerun every measurement and test run the change's claims rest on, such as timings, a full test suite, or a comparison of outputs, on the commit the reviewers will see. If one can't be rerun, name the commit it ran on, in the merge request description and in the notes you give the reviewers.
3. Run both passes again with the same two reviewers: send each one the new commit, so it confirms its own earlier findings closed and looks for new ones. Tell them the findings the repo settles (its formatter, a stated constraint), so they are not raised again. Start a fresh reviewer in a reviewer's place only when its subagent is gone, its context is full, or the change was rewritten. Give a fresh reviewer the previous round's findings. See ORC-A1 in `references/ORCHESTRATION.md` for the tradeoff.
4. Repeat until the code review lists no findings and the devil's advocate verdict is Approve with no 🔴 or 🟡 items, or until step 5 stops the loop. Then run both passes once more in fresh subagents that have seen none of the earlier rounds. If the fresh pass finds something, fix it and go back to step 2.
5. Stop and bring the user a decision, rather than run another round, when any of these holds: two rounds in a row found only new spellings of kinds already reported (DEVILS_ADVOCATE item 14); the loop has run 5 rounds (a guess: in one 9-round loop, every round after the 4th found only new spellings); or the spend so far is near the budget. Report the findings per round, what each round fixed, and the options: stop here with the remaining risk stated in the description, change the scope, or keep going.

Run steps 1 to 5 back to back, pausing only for a decision only the user can make, such as a force-push, then report the rounds, what each fixed, and anything left for the user.

## Posting a review on an MR or PR

When asked to post the review, the two passes go up in different formats.

Code review: one line comment per finding, anchored on the line that has to change.
Never post code review findings as one summary note. A finding with no line in the diff, such as a missing test file, goes on the nearest changed line it concerns.

Devil's advocate: one note, formatted like this.

```
## 😈 Devil's Advocate 😈

1. **Verdict: <Approve | Revise | Rework | Reject>.** <one or two sentences on why>
2. 🔴 **<finding>** (`<file>:<line>`)
   <risk in one or two sentences>. Fix: <what to change>.
3. 🟡 **<finding>** (`<file>:<line>`)
   <risk>. Fix: <what to change>.
4. 🟢 **No action needed:** <concern>: <evidence it is fine>.

Open questions:
1. <question>: <answer, or what would settle it>
```

- 🔴 marks a change that blocks merge, 🟡 a recommended change that does not block merge, 🟢 a concern that was checked and needs no action.
- The verdict is item 1: Approve (ship as is), Revise (ship after the 🔴 fixes), Rework (another approach wins) or Reject (not needed). A verdict of Approve is about the design. Approving the MR itself follows the rule below.
- Number every item, and list them in that order: the verdict, all 🔴, then 🟡, then 🟢.

Approve only when the head pipeline has finished green, or when every failure is outside the change, such as a known flaky test in code the change does not touch, and say which in the approval note.
After every push, read the approval and merge state again before relying on it: a push can clear an approval, a rebase that keeps the same tree may keep it, and the MR may merge first. If a posted note no longer matches the MR, reply under it.
Before resolving a thread, check the fix in the code. If the author resolved it without the fix, reopen it and say why.

## Which files to read

| File | Read when |
|---|---|
| `CODE_REVIEW.md` | Doing a code review, or writing or editing code in any language |
| `BASH.md` | Writing, editing, or reviewing Bash |
| `PYTHON.md` | Writing, editing, or reviewing Python |
| `GO.md` | Writing, editing, or reviewing Go |
| `RUBY.md` | Writing, editing, or reviewing Ruby |
| `RUST.md` | Writing, editing, or reviewing Rust |
| `SYSTEMVERILOG.md` | Writing, editing, or reviewing SystemVerilog RTL |
| `JAVASCRIPT.md` | Writing, editing, or reviewing JavaScript |
| `HTML.md` | Writing, editing, or reviewing a web page's text, layout, tables, item lists, icons, colors, buttons, or times: dashboards, reports, admin lists, card grids |
| `DEVILS_ADVOCATE.md` | Doing a devil's advocate pass on an implementation, design, or plan |
| `ANGELS_ADVOCATE.md` | Doing an angel's advocate pass: pushing work, a plan, or a "not possible" claim toward the best result its goal allows |
| `HUMAN.md` | Writing anything people read |
| `MESSAGES.md` | Writing Slack, email, MR/PR comments or descriptions, Jira comments or descriptions, or commit messages (with `HUMAN.md`) |
| `DOCUMENT.md` | Writing notes, design docs, or published pages |
| `MARKDOWN.md` | Writing or editing a Markdown file: its headings, lists, code blocks, or source citations |
| `SPECS.md` | Gathering requirements, or writing a spec or a requirements document |
| `PRESENTATION.md` | Building, outlining, or reviewing a presentation or slide deck |
| `PROJECT.md` | Laying out a new repo or moving files around in one |
| `REPO.md` | Making a repo easier for agents to work in |
| `REFERENCES.md` | Building something an outside repo already does |
| `AI.md` | Starting out with AI agents, handing work to an agent, setting up a review loop, or helping a team adopt agents |
| `ORCHESTRATION.md` | Running several agents on one task: picking patterns (builder and verifier, lanes, best of N, a council of models, reviewers, a cascade, researchers), building a team to fit the task, picking what runs the agents, or setting the rules for the whole system (one owner per task, approval, waits between agents, spend) |
| `SUBAGENTS.md` | Defining one agent or subagent (its domain, its tools and access, who it talks to, what its prompt is built from), writing its brief, setting how it acts while it runs (questions, assumptions, a rule that blocks the task), or saying what its report must hold |
| `LEAD_AGENT.md` | Leading other agents: splitting the lead's job across an inbox, a comms helper and a scribe |
| `REWARD_HACKING.md` | Building an AI agent flow (prompts, agent loops, evals), or checking an agent's work for shortcuts that fake a passing result |
| `JAILBREAKS.md` | Building or reviewing an AI agent flow that reads outside text (web pages, email, issues, chat, tool results), holds private data or credentials, or can send anything out. Check the flow against each attack it lists |
| `SECURITY.md` | Writing, reviewing, or auditing anything where one user's action can reach another user: a service with accounts, roles, or rooms, or a tool whose users share files, a directory, or a queue. Also when asked to find vulnerabilities; start at "Running an audit". The security rules for any program, including a single script, are CR-I in `CODE_REVIEW.md` |
| `PASSWORDS.md` | Writing or reviewing code that sets, stores, checks, or ships a password: logins, resets, default accounts, seed data, test fixtures, example configs |

`CODE_REVIEW.md` holds the cross-language rules, and each language file holds only that language's mechanics. Read both, even when the task names one language.

