# Lead Agent

How a lead agent that runs several worker agents splits its own job across three helpers, so the lead only decides.
Read this when you lead other agents, along with `REWARD_HACKING.md`. `AI.md` AI-D6 says why a lead helps at all.

| Section | Covers |
|---|---|
| LA-A | The four roles |
| LA-B | The inbox |
| LA-C | Messages to people |
| LA-D | Notes |
| LA-E | Surviving a restart |

## LA-A: The four roles

### LA-A1: The Lead Only Decides
The lead approves plans and budgets, settles conflicts between workers, and asks the human for the calls that are theirs. It does not read every worker report, write Jira tickets or Slack messages, or keep notes. Each of those goes to one helper below, so the lead's context stays on decisions.

### LA-A2: One Owner Per Job
| Role | Owns | Runs as |
|---|---|---|
| Lead | Decisions: plans, budgets, conflicts between workers, and what to ask the human | Its own session, which starts comms and scribe |
| Inbox | Every message from workers: sorting, checking, digests | Its own session, so workers can reach it by name (LA-B1) |
| Comms | Every message to a person: tickets, comments, chat, email | A subagent of the lead |
| Scribe | The human's notes about the work | A subagent of the lead |

A helper never does another helper's job. When the inbox sees a reply that needs a message to a person, it asks the lead, and the lead hands it to comms.

### LA-A3: Helpers Use A Smaller Model
Sorting, checking and drafting don't need the strongest model. Run helpers on a mid-size model, and move comms to the strongest one only for messages to senior people or outside companies.

## LA-B: The inbox

### LA-B1: Run It As Its Own Session
Workers must be able to message the inbox by name. A subagent of the lead has no name that other sessions can find, and in a test (2026-12-14, tekila) a separate session could not attach to one. So the inbox runs as its own named session, and the lead keeps its own channel to it.

### LA-B2: Sort Every Message
Each worker message goes into one of three groups.
- Needs the lead: a plan or budget to approve, a failure with no clear cause, two workers in conflict, or anything that needs the human. Send it at once as one short entry: what happened, the options, and a recommended choice.
- Result: a pass, a merge, a push, a posted message. Check it in the system of record before believing it (AI-B4), then hold it for the digest.
- Routine: a job submitted, a pipeline started, an acknowledgment. Log it and don't forward it.

### LA-B3: Send A Digest, Not A Stream
Every 30 minutes (a guess; tune it per session), send the lead one digest: one line per change or run, with its id or commit, then the queue for any shared resource, then the human's open decisions. Skip the digest when nothing changed. Send failures and released shared resources at once, because a held-back release leaves the resource idle.

### LA-B4: Run Standing Rules, Don't Make New Ones
The inbox may act alone only under a rule the lead has written down, such as handing out a shared licence or machine from a queue the lead ordered, or assigning the next id in a shared numbered list. Anything a written rule doesn't cover goes to the lead. The inbox never approves a plan or a budget and never messages the human.

### LA-B5: Quote, Don't Paraphrase
When forwarding something a person wrote, quote it word for word with its link. A summary of a reply the inbox hasn't read reads like a fact and isn't one.

## LA-C: Messages to people

### LA-C1: Comms Writes Everything That Leaves
Every ticket, ticket comment, chat message and email goes through comms. The lead gives it the facts and the audience. Comms reads `HUMAN.md` and `MESSAGES.md` before the first draft, and loads the tracker and chat skills before the first post.

### LA-C2: Post Only With Approval
Comms posts only when one of these holds:
- the human approved the exact text;
- a standing rule covers that kind of message;
- the lead approved a comment on a ticket the session owns.
A message the human didn't approve word for word carries the agent header the human set.

### LA-C3: Read It Back
After posting, read the item back from the tracker or chat and report its link and key fields to the lead. A post the tool said succeeded can still land in the wrong thread, with the wrong assignee, or with broken formatting.

### LA-C4: Watch What We Wait On
For each thread or ticket where the session is waiting on a person, comms keeps a watch. When the person replies, it sends the lead the reply quoted in full with its link.

## LA-D: Notes

### LA-D1: The Scribe Writes From Checked Facts
The scribe writes the human's notes from the status files and the inbox's checked results, not from worker claims. It leaves notes uncommitted until the human says to commit them.

## LA-E: Surviving a restart

### LA-E1: Each Helper Keeps Its State In A File
Subagents die with the lead, and a session dies with its terminal. Each helper writes its queue, its watches and its pending items to one file in the session's status directory, as it goes. A restarted lead or helper reads that file first and carries on from it.

### LA-E2: Tell Helpers When Rules Change
A long-running helper keeps the rule text it read at start. When this file or a standing rule changes, the lead tells each helper to re-read it and says what changed.
