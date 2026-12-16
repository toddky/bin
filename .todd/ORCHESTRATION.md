# Orchestration

Ways to run more than one AI agent on the same piece of work, how they compare, and the rules that hold whichever one you pick.
`AI.md` section AI-D covers when to split work, how to budget a loop, and when to stop a stuck agent. This file doesn't repeat those, and covers what runs the agents once you have split the work.

| Section | Covers |
|---|---|
| ORC-A | The approaches |
| ORC-B | Picking one |
| ORC-C | Rules for any approach |

## ORC-A: The Approaches

The five approaches below go from least to most setup. Each one keeps everything the one before it has, and adds something to run and look after.

| | Subagents in one session | Script loop | Long-lived agent processes | Lead agent with a question queue | Ticket board for agents |
|---|---|---|---|---|---|
| Example | Claude Agent SDK [1] | Your own script (AI-D8) | A control plane on a message bus | AgentBeacon [3] | Paperclip [4] |
| What runs | One parent loop that starts child loops | Plain code that starts a fresh agent for each step | One OS process per agent, kept alive between tasks | A local server that starts CLI agents | A server and web UI that wake agents for tickets |
| How work is given out | The parent calls a subagent by name or description | The script hands each step its input in files | A shared goal split into one slice per agent, plus commands to one agent, a tag, or all | A lead agent splits the task and delegates | Tickets with one assignee each, under goals and projects |
| Where the human comes in | The parent conversation | Wherever the script stops and asks | One entry agent, and an approval for each edit to an existing file | One queue of questions with labeled choices | Approval stages, pause, reassign |
| State kept | Session transcripts | The files each step writes | A git workspace, a memory store, and a progress log per agent | A database and a shared wiki per project | A database with an activity log and budgets |
| Lives past one session | No | In files only | Yes | Yes | Yes |

### ORC-A1: Subagents In One Session
A parent agent starts child agents, each in its own conversation, and only the child's final message comes back to the parent (AI-D1). A library can run this from your own code, with a cap on how deep subagents nest and a spend limit that stops the run. Nothing runs after the parent exits, so there is nothing to keep up. Source: [1], [2].

### ORC-A2: Script Loop
Plain code owns the loop: the order of steps, retries, timeouts, and what counts as done. Each step starts a fresh agent and passes its result on in files (AI-D8). Use this when the steps are known before the run starts, because code follows a fixed order every time and an agent choosing the order does not.

### ORC-A3: Long-Lived Agent Processes
Each agent is its own OS process with its own git checkout and memory, and stays up after its task, waiting for the next one. A supervisor starts and restarts them, and agents and the operator talk over a message bus. The human talks to one entry agent, which splits a shared goal into one slice per agent and asks the others for answers. This breaks AI-D7 (start agents per job, not a roster) on purpose, so use it only when each agent owns a repo or a tool and must keep what it learned between tasks. Each agent also holds memory while it waits, so count the RAM per agent before you start ten.

### ORC-A4: Lead Agent With A Question Queue
You give a task to a lead agent, which breaks it down and hands parts to other agents. Agents ask questions as "structured questions with labeled options", and each level of the hierarchy "only escalates genuine ambiguities upward", so you answer from one queue instead of watching every agent. Check how such a tool keeps one agent's files apart from another's, since the docs may not say. Source: [3].

### ORC-A5: Ticket Board For Agents
Agents are staff on an org chart, and work is tickets with "a single assignee and execution locks", under goals and projects. Budgets exist per company, agent, project, and goal, with "warning thresholds and hard stops". Hires and finished work go through approval stages. Check whether it sends usage data, and turn that off for company work (ORC-B4). Use this when several people hand work to agents and need to see who has what. Source: [4].

## ORC-B: Picking One

### ORC-B1: Start With Subagents
Use subagents in one session (ORC-A1), or a script loop (ORC-A2) when the steps are fixed, until a run needs something it can't give: an agent that remembers between sessions, work that runs while you are away, or more than one person giving out work. Each step to the right in the ORC-A table adds a server, a database, or a process to keep running, and none of that makes one agent's output better.

### ORC-B2: Pick By What Must Outlive The Session
Name what has to be there tomorrow before you pick. If only the code has to last, git holds it and subagents are enough. If an agent's notes on a repo have to last, give each agent its own process and memory (ORC-A3). If the assignments and the record of who approved what have to last, use tickets (ORC-A5). Whichever you pick, when more than one person approves agent work, check that it logs each approval with who gave it and when. Without that log, nobody can later tell whether a bad change was approved or slipped through. Source: [4].

### ORC-B3: Count The Shared Limits
Agents that share one API key share its rate limit and its budget. Ten agents at once can hit the tokens-per-minute cap and fail on rate-limit errors that one agent never sees. Before you add agents, check the key's limit, and start fewer agents or space out their work.

### ORC-B4: Read The License And What It Sends Home
Before you run an orchestrator on company code, check its license and whether it sends usage data, since it sees every prompt and every file the agents touch. Also check how it must sign in to the model provider, since some providers allow only an API key for tools built on their SDK. Source: [1], [3], [4].

### ORC-B5: Check It Can Pause And Steer
Before you pick an orchestrator, check two things: it can pause an agent until a person approves, and you can send a running agent a correction partway through its task. ORC-C2 and ORC-C7 need the pause, and fixing a wrong direction early needs the correction. A tool that lacks either ends up with workarounds built on top of it. Source: [6].

## ORC-C: Rules For Any Approach

### ORC-C1: One Owner Per Task
Give each task exactly one assigned agent, and lock it while that agent works. Two agents on one task each finish half of it, or both change the same file. A mention or a question to an agent is not an assignment, so it doesn't start work. Source: [4].

### ORC-C2: Edits To Existing Files Need A Human
Let an agent create new files on its own, but hold each change to a file that already existed, and each delete, until a person allows it. Run reviewers with read-only access. No agent runs in a mode that skips confirmations, so the orchestrator decides each write, not the agent. Risky work, such as a production change or a database upgrade, needs its own separate yes, even inside a run you already approved. Keep the credential it needs where the agent can't open it, such as a password manager a person unlocks, so the agent can't skip asking. Source: [5].

### ORC-C3: Progress Counts Only With Evidence
Count a step as done only when the agent's report quotes the exit criterion, the command it ran, and that command's output. Anything else counts as zero, so an agent can't report progress it didn't make. To stop an agent that makes none, see AI-D9. See also `REWARD_HACKING.md`.

### ORC-C4: Questions Come With Choices
When an agent needs a person, have it ask with labeled options and a free-text field, and let each level answer what it can before passing the question up. A person can answer a choice in seconds from a queue, and an open question from each of ten agents buries them. Source: [3].

### ORC-C5: Break Waits Between Agents
When agent A waits on agent B and B then asks A, return the second ask at once as deferred instead of letting both wait. Two agents waiting on each other hang until a timeout, and the timeout looks like a slow model, not a deadlock.

### ORC-C6: A Spend Stop Comes Late
Set a spend limit that stops the agents, not only one that warns, and set it below what you can afford to lose. The stop acts on spend already recorded, so work in flight runs past it [4]. To size the budget for a loop, see AI-D4.

### ORC-C7: Decide, Then Log The Assumption By Risk
When an agent is unsure, have it make the call, write down the assumption, and keep going, instead of stopping to ask. A person reads the log every few days. An agent that stops on every doubt makes the person the bottleneck. Source: [5].

Mark each assumption by what it costs to undo if it turns out wrong:

- 🔴 High: it can't be undone, or it reaches people outside the run. Examples are deleted data, a production or shared-service change, something merged, posted, or sent, and anything touching spend, credentials, or permissions.
- 🟡 Medium: it can be undone, but it costs more than reverting the agent's own commit. Examples are an interface or file format other agents build on, the choice of approach for the run, a long or costly job that would run again, and a pushed branch or draft MR.
- 🟢 Low: reverting the agent's own commit fixes it, and nothing else depends on it. Examples are names, file layout, and a default a test would catch.

On 🟢, the agent decides and keeps going. On 🟡, it decides, keeps going, and logs what would have to be redone. On 🔴, it keeps going only on work that is still reversible, and anything ORC-C2 holds stays held. Each entry says what breaks if the assumption is wrong. The log lists 🔴 first, then 🟡, then 🟢. When the agent can't tell the level, it picks the higher one, because a wrong 🟢 hides a real risk and a wrong 🔴 costs a minute of reading.

### ORC-C8: Report The Cleanup, Check When It's Missing
Have each agent remove its own worktrees and temp files as its last step, and name the removed paths in its final report. When the report doesn't name them, or the agent crashed, timed out, or hit a spend stop before it reported, the agent that started it checks those paths and removes what is left. An agent that is stopped never runs its last step, so silence doesn't mean it cleaned up. Source: [5].

## References

1. Claude Code docs, [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview).
2. Claude Code docs, [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents).
3. [AgentBeacon](https://github.com/adrq/agentbeacon), README.
4. [Paperclip](https://github.com/paperclipai/paperclip), README.
5. Michał Prządka, ["I Am a Factory Worker Now"](https://www.michalprzadka.com/blog/factory-worker), 2026-12-06.
6. Alexander Osmonov, ["What every Agent Harness is missing"](https://glass.ramp.com/news/what-every-agent-harness-is-missing), Ramp, 2026-12-09.
