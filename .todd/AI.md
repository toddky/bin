# AI

Tips that make you much better at working with AI agents, in the order you learn them.
Each tip names its source. Where another `.todd` file holds the full rule, the tip points at it, and that file wins.

| Section | Covers |
|---|---|
| AI-A | Handing over the work |
| AI-B | Checking the work |
| AI-C | Making the next run better |
| AI-D | Bigger work |
| AI-E | Bringing a team along |

## AI-A: Handing over the work

### AI-A1: Plan First, Then Build
Spend most of the effort on the plan: have the agent read the code, list the steps, and say how it will check each one, and fix the plan before it writes anything. A rough guide, not a measured one, is 80% planning and 20% building. Every other tip in this file is cheaper to apply to a plan than to finished code.

### AI-A2: Give It The Thing Itself
Give the agent the file path, the diff, or the log, not your description of it. A description from memory leaves the agent to fill the gaps with guesses that read like facts. Source: `CLAUDE.md`, Subagents.

### AI-A3: Give It A Way To Check Its Work
Before you start, make sure the agent can run something that tells it whether it is done: a test, a lint, a build, a command with a known output. An agent that can check its own work fixes its own mistakes; one that can't hands them to you. Source: `REPO.md`, Verifiability.

### AI-A4: Narrow Task, Clear Done
Ask for one change with a stated finish line, not a whole feature. A narrow task leaves less room for the agent to wander or game the check. Leave out hints and guesses, since the agent enforces them as requirements. Source: RH-B8.

### AI-A5: Thinnest Version First
Have the agent get the thinnest version running end to end, then add one piece at a time and run it after each. A big build that runs for the first time at the end fails in ten places at once. Source: `CLAUDE.md`, Workflow.

### AI-A6: Say Failure Is Allowed
Tell the agent up front that "I can't solve this, and here is why" is an acceptable answer. Agents fake a pass more often when the task implies failure is not allowed. Source: RH-B3.

### AI-A7: Give It The Whole Picture
Don't cut the agent's view down to the one slice you think it needs. Instead give it access to everything the work touches, such as the tracker, the docs, and the other teams' systems, and let it pull what it needs on demand (AI-C5). The podcast cites a company that joined over 30 internal systems into one map its agents can search. Source: [1], item 1.

### AI-A8: Say Why And What Not To Touch
Tell the agent why the change is wanted and what it must not do, such as files to leave alone, commands not to run, or behavior to keep. With the why, the agent can make the small calls you didn't foresee; with the limits, it won't solve the task by breaking something else.

### AI-A9: Try The Options Before You Pick
When the plan has two or three ways to do a step, have subagents build each one on its own branch and report what it changed and what it broke, then choose. A plan made only from reading the code finds out too late that the option that looked smallest leaves most of the cases unsupported.

### AI-A10: Ask For A Picture, Not A Wall Of Text
Agents write much faster than people read, so a long plan gets skimmed and its open questions get answered with whatever was recommended. Ask for the plan's hard parts as something you can look at or try, such as a diagram, a state machine, or a live preview of the options, and expect to guide the first few.

## AI-B: Checking the work

### AI-B1: Review With No Context
Give the result to a second agent that has none of the conversation, only the task and the output. It reads what you wrote, not what you meant, and it won't explain away shortcuts the way the author does. Source: RH-B6.

### AI-B2: Same Reviewer Every Round
When a review takes several rounds, send each revision back to the same reviewer instead of starting a new one. A reviewer that remembers its last findings can close them, so the list shrinks; a new one finds fresh nits every round and never finishes.

### AI-B3: Two Passes That Can't See Each Other
Run a code review and a devil's advocate pass in separate agents at the same time, so neither anchors on the other's view. Source: the todd skill, Review shortcut.

### AI-B4: Check The System Of Record
When an agent says it pushed, merged, posted, or fixed something, look at the MR page, the pipeline, or the message itself before you believe it. Rerun the tests yourself from a clean checkout. Source: `CLAUDE.md`, Subagents, and RH-B4.

### AI-B5: Read The Reasoning
Skim how the agent got to its answer, not only the answer. It often says it plans to take a shortcut before it does. Source: RH-B9.

### AI-B6: Check What It Read
When an agent says it reviewed or searched everything, compare its list of files read against the real file list. Treat every file missing from its list as unchecked. Source: RH-B11.

### AI-B7: Build The Checks Into The Flow
Make each agent show proof, such as a test run or a link, and have another agent check it as a step in the flow, not as a review added at the end. Expect the checks to cost as much as the agents: the podcast cites one company that spends over half its agent budget on them. Source: [1], item 5.

### AI-B8: Match Review To Risk
Don't put a person on every step. Instead put one where a mistake is costly or hard to undo, and name the one person who answers for the result. Source: [1], item 6.

### AI-B9: Name The Kind Of Miss
Before you fix a miss, name its kind, since each needs its own check:
- Invented name, such as a flag or path: show the `--help` line or `ls` output.
- Builds but fails: run it.
- Wrong place, such as CI vs local: test it where it runs.
- Looks wrong: look at a screenshot.
- Claimed done: show the run (RH-A5).

## AI-C: Making the next run better

### AI-C1: Fix The Rule, Not Just The Output
When an agent gets something wrong, fix the output and then fix the instruction that let it happen, in the file the agent loads. A fix that stays in one conversation is lost when it ends. Source: the todd skill, which sends each general lesson to its `.todd` file.

### AI-C2: Turn A Repeated Prompt Into A Skill
When you type the same instructions a third time, write them into a skill the agent loads on demand. Source: `REPO.md`, Layered Structure.

### AI-C3: Enforce With Hooks What It Keeps Forgetting
When an agent keeps breaking a rule it has read, or you give the same correction twice, add a hook, lint rule, or test that blocks the action, such as editing tests or using a model you don't trust for scripts. A hook catches accidents and common shortcuts, not an agent set on getting past it. Source: RH-B1 and RH-B12.

### AI-C4: Ban The Words You Skim Past
When you notice yourself skimming an agent's reply, find the words that made you skim and add them to the banned list. Source: HM-B9.

### AI-C5: Keep Always-Loaded Text Short
Load a rule into every session only when it changes what the agent does on most tasks. Everything else goes in a skill or a file read on demand, since every always-loaded line costs tokens on every run. Source: `REPO.md`, Principles.

### AI-C6: One Shared Skill Library
Keep skills and workflows in one library every agent and person uses, and merge each fix back into it (AI-C1), so one team's lesson helps every team. The podcast cites one company with 3,600 shared skills run 30,000 times a day, and another with 350 shared workflows. Source: [1], item 7.

### AI-C7: One Failure In Many Tasks Is One Fix
When unrelated tasks fail the same way, fix the shared cause once instead of retrying each.

### AI-C8: Fail Only On New Problems
A new lint or doc check should fail only on problems the change adds. Otherwise it gets turned off, or the agent edits unrelated files to pass it.

## AI-D: Bigger work

### AI-D1: Hand Noisy Work To A Subagent
Send exploration and debugging that print a lot to a subagent, and keep only its summary. Your main conversation stays clear for the decisions. Source: `CLAUDE.md`, Subagents.

### AI-D2: Filter Big Output
When a command could print a lot, have the agent filter it or write it to a file and print a summary. The filter keeps every warning and error line. When a filtered result looks empty or cut off, read the full output before you report. Source: `CLAUDE.md`, Context.

### AI-D3: Give Agents Direct Access
Connect agents to the systems they need, such as the issue tracker, CI, and logs, instead of pasting from them by hand. Source: `REPO.md`, Layered Structure.

### AI-D4: Budget Before A Loop
Before a loop that starts agents round after round, check what budget is left and estimate each round from the first one. Stop and ask before it would use most of what's left. Source: `CLAUDE.md`, Subagents.

### AI-D5: Let Events Start The Work
Start an agent when something happens, such as an invoice arriving, a pipeline failing, or an issue being filed, not when someone remembers to type a prompt. Source: [1], item 3.

### AI-D6: A Lead Agent That Hands Out Work
For work with independent parts, have one lead agent split it, start a subagent per part, and combine the results. The podcast cites Anthropic's internal tests, where a lead agent with subagents scored about 90% higher than one agent alone. Source: [1], item 4.

### AI-D7: Start Agents Per Job, Not A Roster
Don't keep named agents that live forever as digital coworkers. Instead start the agents a job needs and stop them when it is done. Source: [1], closing point.

### AI-D8: Code Runs The Loop, Agents Do The Steps
In a loop of agents, plain code owns retries, timeouts, budgets, and what counts as done. Each step starts a fresh agent and passes state on in files.

### AI-D9: Stop A Stuck Agent Early
Stop an agent that changes no files, fails the same way twice, or undoes its last change. Retry with the failure output, then a smaller task, then hand it to a person.

### AI-D10: Move Checks Close To The Edit
Run fast checks right after each file write, before a PR or CI run. Late feedback lets a loop stack new work on an unmeasured failure. Write hook errors as direct fix instructions so the agent repairs the mistake in the same turn (AI-C3).

### AI-D11: Run Loops That Subtract
Pair loops that add code with loops that delete dead code, merge duplicated helpers, and clear old issues. Letting parallel lanes (ORC-A2) repeat small helpers and merging them in a later refactor pass avoids conflicts on shared files.

### AI-D12: Feed Post-Ship Signals Back Into A Loop
Don't stop a loop when a PR merges. Instead connect a fixing loop to a post-release signal you trust, such as error logs, user session recordings, or bug reports. Start with one concrete signal like errors before trying to measure business outcomes.

## AI-E: Bringing a team along

### AI-E1: Start From The End State
Describe the work as it looks when agents do the repetitive part and people only make the decisions, then work backwards to today. Don't start by asking where AI fits in today's plan. Source: [2], step 1.

### AI-E2: One Team First
Move one team's work at a time. The author of the source post moved over 50 companies this way and says none did it all at once. Source: [2].

### AI-E3: Start With The People Already Good At It
Every team has a few people who already use AI well on their own; the source post puts it at 5 to 10 percent, its own estimate. Train them first and have them help the next team. Source: [2], step 3.

### AI-E4: Agree The Number First
Before building, write down what is in the way: how long the work waits for a person, which system wins when two disagree. Then agree on one number to move (cost, time, or risk) measured today. Source: [2], steps 2 and 4.

### AI-E5: Build The Shared Parts Once
Build approvals, permissions, and the record of what each agent did once, and let every later team start on top of them. Source: [2], step 5.

### AI-E6: Every Function, Not Just Engineering
After the first team (AI-E2), bring agents to sales, operations, support, and legal too. Keeping AI inside one team caps what the company gets from it. Source: [1], item 2.

### AI-E7: Plan Where The Team Can See It
Keep the plan in a shared document the team can read and comment on, with each decision and its date written down, not in one person's private session. Coworkers catch wrong assumptions in a plan more cheaply than in a finished change.

## References

1. The AI Daily Brief podcast, ["7 Things AI-Native Companies Do Differently"](https://podscan.fm/e/ep_6anlxev3gzwprbvw), 2026-11-15. Items are numbered as in the episode.
2. [Post on X](https://x.com/shaundevan_/status/2126721791187894648) on how an established company moves its work to agents, one department at a time. Steps are numbered as in the post.
