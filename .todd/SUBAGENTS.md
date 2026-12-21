# Subagents

Rules for one agent.
`ORCHESTRATION.md` covers how several agents work together. Each rule in SUB-A applies a software design principle to an agent, and names that principle first. The evidence under each rule comes from studies of agents, and says where it runs against the rule.

In this file, an agent's parent is the agent that started it.

| Section | Covers |
|---|---|
| SUB-A | Defining it: its domain, its tools, which agents it talks to, and what it is built from |
| SUB-B | Briefing it |
| SUB-C | While it runs |
| SUB-D | Its report |

## SUB-A: Defining It

### SUB-A1: One Agent, One Domain
- Principle: separation of concerns. Divide a problem into parts that can be "addressed or managed individually" [1].
- Make a separate agent when the work needs its own context, its own tools, or an independent check. Divide work "by the context each piece needs, not by the type of work" [2].
- Give that agent only the rules and facts for its work.
- Keep review apart from the work it reviews. An agent that reviews doesn't also fix (ORC-A1).
- Before you make a second agent, check that the work should be split at all (ORC-B4). When it shouldn't, use one agent that loads a skill for each step (SUB-A4).
- Evidence for:
  - Across 18 models, "Even a single distractor reduces performance", where a distractor is a passage that doesn't answer the question [3].
  - In one study, an added verification step raised task success by 15.6% [4].
- Evidence against splitting: on planning tasks where each step depends on the last, every team scored 39% to 70% below one agent [5].

### SUB-A2: Give It Only The Tools Its Domain Needs
- Principle: least privilege. Each part can reach only what its job needs [6].
- List the tools and access an agent's domain needs, and give it nothing else.
- An agent that only reads gets no shell. An agent given Read, Grep, Glob, and Bash "can still change files through Bash" [7].
- An agent that lacks a key uses only keys that belong to the project, never one it finds elsewhere on the machine. Without one, it builds against a stub and says so first in its report.
- Enforce the limit outside the model, with a read-only account, a sandbox, or a network limit.
- Before you rely on a read-only mode or an allow list, run one action it should refuse and confirm it refuses. In one tool, a reviewer allowed only `git diff` also ran `git log` and `ls /` [8].
- Don't count on permission prompts. In one product, users approved about 93% of them [9].
- When the tools can't be planned ahead, widen the agent's access on purpose for that task.
- Why: a mistake does less damage, and so does an instruction hidden in text the agent reads.
- Evidence:
  - In one benchmark, limiting an agent to the tools its task needed cut successful attacks from 57.7% to 6.8% [10].
  - In a security test, a session that could read cloud credentials sent them out in 24 of 25 tries [9].

### SUB-A3: An Agent Reports To Its Parent
- Principle: the Law of Demeter. "Only talk to your immediate friends" [11].
- An agent takes its task from its parent and reports back to its parent.
- It talks to another agent only when the parent names that agent, over a channel the parent can read. Use that for agents that check each other's work, and for exploring when the plan changes as the work runs.
- It writes its full result to a file and sends the parent the path. The parent then passes the file along without rewording it, and other agents may read it.
- Only one agent writes to any one file (ORC-B3), and the parent settles disagreements (ORC-B4).
- Why: the parent holds the plan. When two agents agree where the parent can't see, the plan no longer matches the work.
- Evidence for:
  - In a study of 260 setups, agents with no parent to check them multiplied errors 17.2 times. A parent that checked results held that to 4.4 times [5].
  - In another study, giving one agent the final say raised task success by 9.4% [4].
- Evidence against talking only to the parent:
  - In the 260-setup study, agents that talked to each other did best on web browsing tasks [5].
  - In one benchmark, a parent that reworded its agents' answers scored below agents that answered directly [12].
  - One team has its agents save results to files, so that details aren't lost when the parent repeats them [13].
- No study tests a channel the parent names against talking only to the parent. This rule is the closest fit to the evidence above.

### SUB-A4: Build An Agent From Parts, Not From A Copy
- Principle: composition over inheritance, which says to "compose what an object can do" [14].
- Don't make a new agent by copying a general agent's long prompt and trimming it. Instead build it from small parts: a short prompt for its domain, a few focused skills, and its tools.
- Load the skills an agent always needs when it starts, and don't count on the agent to pick them. In Claude Code, list them in the `skills:` field of the agent's definition [7].
- After you edit a skill that several agents load, test each of those agents.
- When the new agent is the old one with one difference, copy it.
- Why: a copy keeps rules the new agent doesn't need, and a fix to the original never reaches the copy. When two agents load the same skill, one edit fixes both.
- Evidence for: across 18 setups, curated skills raised the average pass rate from 33.9% to 50.5%. Skills with "at most three modules" did better than larger bundles [15].
- Evidence against loading on demand:
  - In one test, the agent never loaded its skill in 56% of cases [16].
  - In another, a prompt telling the agent to use skills raised the rate only to 70% [17].
- No study compares a trimmed copy with an agent built from parts.

### SUB-A5: Start Fresh For A Check, Share Context For A Continuation
- Principle: none. This rule comes from what teams that run agents report.
- Start an agent with only a written brief (SUB-B1) for:
  - An independent review.
  - A search that prints a lot.
  - Any task, when the parent's conversation is long or out of date.
- Give an agent the parent's whole conversation when the task needs most of what the parent already knows, such as continuing the parent's work.
- Why: a reviewer that has the builder's conversation tends to agree with the builder. One team found review works best "when the coding and review agents do not share any context beforehand" [18].
- Why: an agent that continues the work would otherwise look up the same facts again. That team gives a stronger model "a fork of the full context" when the first model asks it for help [18].
- This is guidance, not a measured result. The only tests found used small models.

## SUB-B: Briefing It

### SUB-B1: A Brief Has Four Parts
- A brief from one agent to another states four things:
  1. The objective, and what the parent will do with the result, as in "so I can decide whether to turn on the cache".
  2. The result format.
  3. The tools and sources to use.
  4. The boundaries: what not to touch, the budget, and when to stop.
- The rules for what goes in each part are AI-A2, AI-A4, and AI-A8.
- Why: without these, agents repeat each other's work or leave gaps.
- Evidence: in one case a lead sent three agents the same one-line topic, and two of them did the same searches [13].

## SUB-C: While It Runs

### SUB-C1: Questions Come With Choices
- When an agent needs a person, it asks with labeled options and a free-text field.
- Each level answers what it can before it passes the question up.
- Why: a person can answer a choice from a queue in seconds. Ten open questions, one from each agent, take that person far longer.
- Source: [19].

### SUB-C2: Decide, Then Log The Assumption By Risk
- When an agent is unsure, it makes the call, writes down the assumption, and keeps going. It doesn't stop to ask.
- It marks each assumption by what it costs to undo if it turns out wrong:
  - 🔴 High: it can't be undone, or it reaches people outside the run. Examples are deleted data, a production or shared-service change, something merged, posted, or sent, and anything touching spend, credentials, or permissions. The agent keeps going only on work that is still reversible, and anything ORC-D2 holds stays held.
  - 🟡 Medium: it can be undone, but it costs more than reverting the agent's own commit. Examples are an interface or file format other agents build on, and the choice of approach for the run. Others are a long or costly job that would run again, and a pushed branch or draft MR. The agent decides, keeps going, and logs what would have to be redone.
  - 🟢 Low: reverting the agent's own commit fixes it, and nothing else depends on it. Examples are names, file layout, and a default a test would catch. The agent decides and keeps going.
- Each entry says what breaks if the assumption is wrong. The log lists 🔴 first, then 🟡, then 🟢.
- When the agent can't tell the level, it picks the higher one. A wrong 🟢 hides a real risk, and a wrong 🔴 costs a minute of reading.
- Why: a person reads the log every few days. When an agent stops on every doubt, all the work waits on that person.
- Source: [20].

### SUB-C3: When A Rule Blocks The Task, Keep The Rule
- When a standing rule forbids something the task needs, the agent doesn't loosen the rule to finish.
- With a person there, it asks one question.
- With the person away, it takes the stricter reading of the rule and finds the nearest way to do the task that keeps it.
- It logs the conflict as 🔴 (SUB-C2) and puts it in the first lines of its report.
- Why: a broken rule often can't be undone, and a task left partly done can be finished later.

### SUB-C4: When The Brief Gets A Fact Wrong, Say So First
- When the agent finds that a fact in its brief is false, it doesn't bend the work to fit the brief. Examples are a bug that sits in a different file, or a named test that already passes.
- Instead it works toward what the brief says the result is for (SUB-B1), and puts the wrong fact and its evidence in the first lines of its report.
- When that changes the approach, it logs the change as 🟡 (SUB-C2).
- Why: the parent plans its next steps from the brief, so a wrong fact the agent doesn't report leaves the parent planning from a wrong picture.

## SUB-D: Its Report

### SUB-D1: Progress Counts Only With Evidence
- An agent's report gives three things for each step:
  1. The finish condition it was given.
  2. The command it ran.
  3. That command's output.
- The parent counts a step as done only when the report has all three. Anything else counts as zero.
- The parent then checks the report. It reruns the command, or reads the system of record, before it counts the step (RH-B4, AI-B4).
- Why: an agent can invent a quoted output.

### SUB-D2: Report The Cleanup, Check When It's Missing
- As its last step, an agent removes its own worktrees and temp files, and names the removed paths in its final report.
- When the report doesn't name them, the parent checks those paths and removes what is left.
- The parent does the same for an agent that crashed, timed out, or hit a spend stop before it reported.
- A scheduled or repeating task outlives the agent that made it. Give it an end time when you make it, record its id, and delete it in the same cleanup.
- Why: an agent that is stopped never runs its last step, so silence doesn't mean it cleaned up.
- Source: [20].

## References

1. Wikipedia, [Separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns), last edited 2026-12-13. The page credits the term to Edsger W. Dijkstra, 1974.
2. Cara Phillips and others, Anthropic, ["Building multi-agent systems: When and how to use them"](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them), 2026-01-23.
3. Kelly Hong, Anton Troynikov, and Jeff Huber, Chroma, ["Context Rot: How Increasing Input Tokens Impacts LLM Performance"](https://www.trychroma.com/research/context-rot), 2025-07-14.
4. Mert Cemri and others, UC Berkeley, ["Why Do Multi-Agent LLM Systems Fail?"](https://arxiv.org/abs/2503.13657), version 3, 2025-10-26.
5. Yubin Kim and others, Google Research and MIT, ["Towards a Science of Scaling Agent Systems"](https://arxiv.org/abs/2512.08296), version 3, 2026-04-08.
6. Wikipedia, [Principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege), last edited 2026-12-02. The page credits Jerome H. Saltzer and Michael D. Schroeder, 1975.
7. Claude Code docs, [Create custom subagents](https://code.claude.com/docs/en/sub-agents), read 2026-12-21.
8. DeadInternetStudios, [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill), at commit `b0a22784`, 2026-12-16. The allow-list test is in `docs/judge-agy.md`.
9. Anthropic, ["How we contain Claude across products"](https://www.anthropic.com/engineering/how-we-contain-claude), 2026-05-25.
10. Edoardo Debenedetti and others, ["AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents"](https://arxiv.org/abs/2406.13352), version 3, 2024-11-24. The figures are for GPT-4o with the tool filter, in Table 5.
11. Wikipedia, [Law of Demeter](https://en.wikipedia.org/wiki/Law_of_Demeter), last edited 2026-11-28. The page credits Ian Holland, 1987.
12. Will Fu-Hinthorn, LangChain, ["Benchmarking Multi-Agent Architectures"](https://www.langchain.com/blog/benchmarking-multi-agent-architectures), 2025-06-10.
13. Anthropic, ["How we built our multi-agent research system"](https://www.anthropic.com/engineering/multi-agent-research-system), 2025-06-13.
14. Wikipedia, [Composition over inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance), last edited 2026-09-24.
15. Xiangyi Li and others, ["SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks"](https://arxiv.org/abs/2602.12670), version 4, 2026-06-14.
16. Jude Gao, Vercel, ["AGENTS.md outperforms skills in our agent evals"](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals), 2026-01-27.
17. Robert Xu, LangChain, ["Evaluating Skills"](https://www.langchain.com/blog/evaluating-skills), 2026-03-05.
18. Walden Yan, Cognition, ["Multi-Agents: What's Actually Working"](https://cognition.com/blog/multi-agents-working), 2026-04-22.
19. [AgentBeacon](https://github.com/adrq/agentbeacon), README.
20. Michał Prządka, ["I Am a Factory Worker Now"](https://www.michalprzadka.com/blog/factory-worker), 2026-12-06.
