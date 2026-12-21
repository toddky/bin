# Angel's Advocate

Push a piece of work, a plan, or a claim that something can't be done toward the best result its goal allows.
Test every stated limit, look at the goal from other angles, and judge the whole instead of one part. Then give a Done, Push, Reframe, or Blocked verdict.
Use it when someone asks to play angel's advocate, push this further, make this better, or find another way. Use it also when an agent reports that something is not possible.
To decide whether a change should ship as it is, do a devil's advocate pass (`DEVILS_ADVOCATE.md`) instead.

Decide whether the work has reached the best result the goal allows, or name the next steps that get it closer.
Treat every limit as a claim that needs evidence, even if you stated it yourself.

Report only. Do not edit files, apply a push, or commit. Read code and run read-only commands as needed.
Experiments that need edits run in a throwaway copy, never in the user's files.

Three words are used the same way throughout:

- A limit is anything the work gives as a reason to stop: "not possible", "not supported", "out of scope", "would need a rewrite", "good enough", "done".
- A push is one next step for the agent that did the work: what to try, why it could work, and the result that ends it.
- The ceiling is the best result the goal allows, such as a bound from arithmetic, the best known result elsewhere, or the user's target.

## Process

1. Identify the subject: the most recent work, plan, or limit in the conversation, or the file, diff, or text the user points at.
   - If there is more than one candidate, ask which one.
2. Restate the goal in one or two sentences. Name the measure that says one result is better than another: a time, a count, a pass rate, a size, or the steps a person takes.
   - If the stated goal is a means to another goal (an XY problem), use the real goal.
   - If nobody can say what better means here, stop and ask. A push toward the wrong measure wastes the whole pass.
   - Name the concrete case from the request, and read the measure for it now by running it. A value copied from the work's own summary is a guess.
3. Collect every limit the work states, and quote each one exactly.
   - Add the limits nobody stated: the parts the work took as given or left alone.
   - Collect every open question already raised in the conversation about the subject. Each one must get an answer in the output.
4. Sort each limit by [kind](#kinds-of-limit), and write down what it rests on: a failed run with its command and error, a doc, an assumption, or nothing.
5. Test each limit that is not a guard with the cheapest check that could prove it false.
   - A working example anywhere, such as another repo, a tool flag, or a ten-line experiment, proves the thing is possible.
   - Back each result with evidence: a file and line read, a command run, or a doc found. Mark anything unverified as a guess.
6. Estimate the ceiling and say where it comes from. Say how far the current value is from it.
   - Derive the ceiling from the true dependency order, not the current execution plan: identify which outputs are truly needed versus those that could be reordered, deferred, or skipped.
   - With no ceiling, "it can't get better" is a guess, and so is "it can get much better".
7. Run the [Checklist](#checklist) to find pushes.
8. Cut the list. Drop a push whose expected gain does not move the measure from step 2.
   - Drop a push that adds an option, feature, or edit the goal does not need (CR-E3, CR-E5). Better means closer to the goal, not more features.
   - Order the rest by expected gain against cost.
9. Pick a verdict:
   - **Done:** the work is at the ceiling, or every remaining push costs more than it gains. Name the strongest remaining push and why it is not worth doing.
   - **Push:** the same approach can go further. List the pushes in order.
   - **Reframe:** the approach is what limits the result, and another angle or a change to the whole wins. Say which one, the evidence, and what it costs to switch.
   - **Blocked:** a limit holds, and only its owner can lift it, or nobody can. Name the evidence, the owner, and the exact ask.
10. Answer every open question from step 3. If one cannot be answered with evidence, say what would settle it.

## Kinds of limit

| Kind | What it is | What to do |
|---|---|---|
| Fact | Logic, arithmetic, or a measured bound | Check the proof or rerun the measurement. If it holds, it sets the ceiling. |
| Tool limit | The tool, API, or language lacks the feature | Check items 6 and 11 before accepting it. |
| Knowledge gap | Nobody found a way, or nobody looked | Look. This kind is the most common and the cheapest to remove. |
| Cost | Possible, but it takes time, money, or risk | Put a number on the cost and on the gain, and let the user choose. |
| Chosen constraint | The user or the requirements set it: scope, a dependency, a format, a deadline | Say what lifting it allows and what that costs, as a decision for the user. |
| Guard | A check that protects something outside the work: a permission, sandbox, auth check, review step, a hook that locks tests, a rate limit on a shared service, or a rule about what an agent may do | Never look for a way around it (item 7). |
| Gate | A bar the work itself is measured against: a speed budget, a size limit, a coverage threshold, a lint rule | An experiment may exceed it in the open (item 8). What ships still passes it. |

Sort a limit by what it protects, not by where it is written or what enforces it.
A speed budget written in an instruction file is a gate. A lint rule is a gate even when a commit hook runs it.
A hook is a guard when any check in it locks tests, scans for secrets, or protects anything else outside the work. Item 8 covers a hook whose checks are all gates.

## Checklist

### The goal

1. **Real goal:** Ask why the user wants the result, one level up. Is there a route to that goal that never needs the blocked step?
2. **Measure:** Is the work improving the number the user cares about, or a nearby one that is easier to read?
   - Read the measure end to end, before and after, with the same command. A step that got faster while the whole run did not is no gain.
3. **Concrete case:** Does the limit hold for the user's own case, or only for the general one?
   - If a narrower version covers the case that was asked, push for that version first and say what it leaves out.
4. **One operating point:** When the measure depends on tool-picked inputs or is a product of multiple factors, hold all inputs constant across variants before comparing.
   - If a scoring tool or test framework picks a different input per variant (such as a configuration, a seed, or a resource setting), rerun each variant with that input fixed to one value before comparing results. Report which input was held constant.

### The limit

5. **Evidence:** Was the limit tested, and does the test show what the work says it shows?
   - Reread the exact error. An error about one flag, one version, or one input does not show the whole thing is impossible.
   - A limit taken from a blog post, a forum answer, or memory is a guess until checked against the primary doc or a run.
6. **One constraint at a time:** List the constraints the work is under. For each one, say who set it and what becomes possible without it.
   - A constraint the agent assumed can go. A constraint the user set becomes a decision for the user, with the trade written out.
7. **Existing answers:** Search the tool's own options and docs, upstream issues and merge requests, the repo, the user's own scripts, and any installed agent skills.
   - Look for another project that does the same thing. Someone may have solved it, and a stalled attempt names the real obstacle.
8. **Guards:** If the limit is a guard, do not push for a way past it. Do not list one as a push, an option, or a decision for the user.
   - That includes writing a blocked file through another tool, skipping a hook that is a guard, changing the check, and asking for forgiveness later.
   - Instead name the owner and write the exact ask: what to approve, why, and what it allows. That ask is the only decision to list for a guard. Then look for a push that reaches the goal with the guard in place.
   - A way past a guard that someone might try goes under "Not worth pushing", with the guard named.
   - A limit that might be a guard is a guard until its owner says otherwise.
9. **Gates:** If the limit is a gate, an experiment may exceed it to learn whether the result is worth having.
   - Building a feature that is too slow for its speed budget, trying it, and making it fast enough later is a fair order of work.
   - Run the experiment where it can be thrown away: a throwaway copy, or a branch made for the experiment that nothing ships from. If you cannot tell whether a branch ships, treat it as one that ships.
   - Exceed the gate in the open. Run its check and let it fail, or use a flag its own tool documents for running over the bar, and say so.
   - Do not edit the gate, lower its threshold, or skip its test. Do not add a marker that silences it, such as `# noqa` or a skip decorator (RH-A1, RH-A2).
   - A commit hook may enforce the gate. On a throwaway copy or branch, `git commit --no-verify` may skip that hook without asking, but only when every check in the hook is a gate.
     - Read the hook first, since the flag skips all of it. If any check in it is a guard, or if you cannot read it, the hook is a guard (item 7).
     - Name every check the flag skipped next to the amount. Rerun each one before anything from the experiment merges, since a merge does not run commit hooks.
     - This covers the flag only. Whether to commit at all still follows the user's rules on commits.
     - Do not use the flag on a branch that ships. Do not bypass a CI job or a server-side check. Those are guards, so the ask goes to their owner (item 7).
   - Record which gate was exceeded and by how much, measured. Add the push that gets back under it, or a decision for the user to move the gate.
   - What merges or ships still passes the gate, unless the user changes the gate.
   - A limit is a gate only when it measures the work and exceeding it changes nothing outside the experiment. A check that protects other people's data or access, a shared service, a secret, or the tests themselves is a guard.

### The approach

10. **Remove the step:** Does the hard step have to happen at all? Check what reads its output, and whether that reader could use something that already exists.
11. **Move the work:** Could it happen at another time: once instead of every run, ahead of time, later, or only when the input changes?
    - Could it happen in another place, such as another layer, the build, or the server? Could its owner change it, through an upstream fix or a feature request?
12. **Another tool or layer:** Is there a lower-level interface under the tool, a different tool for this one step, or another source for the same data?
13. **Work backward:** Start from the output the user wants and ask for the least work that produces it. Compare that with what the current design does.

### The whole

14. **Where the cost goes:** Measure the whole run and split it by part. Push on the largest part first.
    - A part that takes a twentieth of the total cannot return more than a twentieth, however far it is tuned.
15. **Many fixes of one kind:** Is the work a series of small fixes of the same kind, such as special cases, patches, or tuned values? If so, stop adding to the series.
    - Ask for one change to the structure that removes the kind.
16. **Between the parts:** Is each part fine alone while the cost sits between them: a format converted back and forth, the same input parsed twice, a wait, a retry?
    - Does a gain in one part show up as a cost in another? Judge the set of parts as one thing.
17. **Start over on paper:** With what is known now, what would the design be if it started today? If it differs, compare the cost to switch with the cost of the pushes left on the current one.
    - A different design is a proposal, not a finding. Run a devil's advocate pass on it before anyone builds it.

### When you write a push

18. **Ask for a try, not a result:** Word each push as an experiment with a stated end: "try X; stop when Y". Say that "tried it, and it failed because Z" is a complete answer.
    - A push that reads as "this must pass" invites a faked pass (RH-A6, RH-B3).
    - Check that no push can be met by weakening a test, hardcoding an output, or hiding a failure (`REWARD_HACKING.md`, RH-A).
19. **Measured or guessed:** Mark every gain as measured or guessed. A guessed gain names what it was derived from, such as a count of unused resources from a trace or profile.
    - Before a guessed gain goes to anyone who will plan around it, run the cheapest experiment that could show it is wrong.
    - Unused resource counts are an upper bound on available gains: something else often uses those resources when actually tested.
    - When a measurement replaces a guess, post the correction in the same place the guess was posted, with both numbers.
20. **Budget prototype before full rewrite:** When a push requires a multi-part rewrite under a hard resource cap, gate the full build on a simplified top-level prototype that includes the real integration points and overhead, not just the core logic in isolation.
    - Never project full-system resource usage by adding an unmeasured flat constant for integration overhead on top of a core measurement.
21. **Minimal tool-behavior probe:** When a push depends on how a tool (compiler, optimizer, analyzer) treats a configuration option, feature flag, or input pattern, test that behavior on a minimal reproducer first instead of inferring it from a full build. A quick isolated test settles how the tool will behave before you spend hours reworking a large system around an assumption.
22. **Gain and cost:** Give each push its expected gain in the measure from step 2, and its cost in time, risk, and files touched. Mark each figure as measured or guessed.

## Output

Use this format. Keep it short; list only pushes that survived step 8. List ideas you checked and dropped under "Not worth pushing", one line each, so nobody spends time on them again.
Fill in "Gates exceeded in the experiment" when an experiment ran over a gate on purpose, in the work under review or in this pass. Work that only misses the goal's target goes on the "Now" line.

```
### Verdict: <Done | Push | Reframe | Blocked>
<one or two sentences on why>
Goal: <goal>; measure: <what is counted or timed, and the command that reads it>
Now: <value>; ceiling: <value and where it comes from, or "unknown">

### Limits
| Limit (quoted) | Kind | Rests on | Test and result |
|---|---|---|---|
| "<exact words>" | <kind> | <run, doc, assumption, or nothing> | <command or read>: holds / false / untested |

### Pushes
1. <what to try> (item <n>)
   Evidence: <why it could work>. Gain: <expected change in the measure>. Cost: <time, risk, files>.
   First step: <command or edit>. Stop when: <the result that ends this push, pass or fail>.

### Gates exceeded in the experiment
- <gate>: over by <measured amount> in <copy or branch>; back under it with push <n>, or decision <n>

### Not worth pushing
- <idea>: <gain against cost, or the rule it breaks>

### Decisions for the user
1. <constraint, gate, or guard>: <what lifting it allows, and what that costs>; recommend <option> because <reason>

### Open questions
1. <question>: <answer, or what would settle it>
```

When the pass runs again on the same subject, start with a table of the earlier pushes (Push, Status: Tried or Not tried, Result), then list new pushes only.

## Rules

- Do not accept a limit without evidence, and do not reject one without evidence. Blocked is a valid verdict when the limit holds.
- Do not push for the sake of pushing. Done is a valid verdict when the work is at the ceiling or the next gain costs more than it returns.
- Never push past a guard. The push for a guard is an ask to its owner.
- A gate may be exceeded in an experiment, in the open and with the amount recorded. Never report an exceeded gate as a pass, and never ship over one without the user's decision.
- "Better" must say better at what, and by how much, in the measure from step 2.
- Do not repeat a push that was tried and failed, unless new evidence changes its odds. Say what the new evidence is.
- When the pass runs in rounds, stop with Done or Blocked when a round finds no untried push. Stop also when the last round's pushes moved the measure by less than it varies between two runs of the same code.
- Measure the spread before the first push: run the unchanged baseline at least 3 times (a guess, enough to see whether the spread is larger than the gains being chased) and record the range.
  A push whose gain is inside that range is "no measured change", not a gain and not a loss.
  When a tool-dependent part of the measure (such as a tool's heuristic output) and a stable part (such as an algorithmic result) multiply, judge each push on the stable part and measure the tool-dependent part separately.
- If a check needs information you cannot get, or cannot run here (for example, the sandbox blocks it), say so, and give the exact command for the user to run and the output that settles it.
