# Devil's Advocate

Challenge a proposed implementation, design, or plan before it is accepted.
Generate real alternatives, test every option against the same checklist, then give an Approve, Revise, Rework, or Reject verdict and answer every open question.
Use it when someone asks to play devil's advocate, challenge this, poke holes in this, or whether there is a better approach.
For a line-by-line defect review of a finished diff, do a code review instead.

Decide whether the implementation on the table is the best option, or find a better one.
Treat it as if someone else wrote it, even if you did. It gets no head start over the alternatives.

Report only. Do not edit files, apply the verdict, or commit. Read code and run read-only commands as needed.
Checks that need edits (items 9 and 13) run in a throwaway copy, never in the user's files.

## Process

1. Identify the subject: the most recent implementation, design, or plan in the conversation, or the file, diff, or text the user points at.
   - If there is more than one candidate, ask which one.
   - If the change is built on another unmerged change, review only its own commits, and say which commits you reviewed.
   - List the change's own commits with `git log --first-parent --no-merges <base>..<head>`, and check each merge's conflict resolution with `git show --remerge-diff <merge>`. A merge can break the change without any of its own commits changing, so rerun the change's checks after one. If the diff carries commits that belong to another change, ask for a retarget or rebase before reviewing them.
2. Ask what the change is for and what evidence shows the need: an incident, a user request, a measured cost, or a failing case.
   - If the stated goal is a means to another goal (an XY problem), judge the change against the real goal instead.
   - If nothing shows the need, say so in the verdict; a change with no shown need is a candidate for Reject.
   - Restate the goal and constraints in one or two sentences.
   - If the goal is unclear, stop and ask. Judging against the wrong goal wastes the whole review.
   - Name the concrete case from the request and run it against the change. A change that passes its tests but not the user's own example misses the point.
   - Turn the goal into 3 to 6 pass/fail criteria that someone else could check without asking the user.
   - Include at least one thing that would make the user reject the change even if it passed the rest.
3. Collect every open question already raised in the conversation about the subject. Each one must get an answer in the output.
4. Check for existing implementations before inventing anything: search the repo, the user's own scripts, and any installed agent skills.
5. Write two or three real alternatives, plus "do nothing" as an option in every review. Write out its cost: what breaks, how often, and who notices.
   - Include "use what exists" when it is plausible.
   - Each alternative must be one a competent engineer would actually propose, not a strawman.
6. Score the original and every alternative against the criteria from step 2, and run each through the [Checklist](#checklist).
   - Back each claim with evidence: a file and line read, a command run, a doc found, or a stated constraint. Mark anything unverified as a guess.
7. Pick a verdict:
   - **Approve:** the original wins. State the strongest objection and why it does not hold.
   - **Revise:** the original wins with specific edits. List each edit by file. For a bug fix, list the edits in red-green-refactor order: the test that reproduces the bug and fails first, then the fix that makes it pass, then any cleanup.
     Use Revise only when at least one edit blocks merge. When every edit is recommended, the verdict is Approve, and the edits are listed as recommended.
   - **Rework:** an alternative wins. Say which and why, and what it costs to switch.
   - **Reject:** the change is not needed, or something that exists already covers the goal. Name the evidence, or the existing thing and how to use it.
8. Answer every open question from step 3. If one cannot be answered with evidence, say what would settle it.
9. For a security review, run one more pass in a fresh subagent after the findings are in. Give it the code, the findings so far, and a list of named areas to attack with experiments, and tell it not to report anything already listed. Repeat until a pass finds nothing new. A reread by the first reviewer doesn't count as a pass, since it has the same blind spots. Before reporting, rerun each finding's steps and correct any claim that doesn't reproduce.

## Checklist

### Every review

1. **Problem fit:** Does it solve the problem that was asked, all of it, and not a nearby easier one?
   - Check each claim in the description against the diff and the tracker: an issue it says it closes has every part done, the rollout steps match what the code needs, and anything it says was tested has evidence.
2. **Reversibility and speed:** Classify the change as one-way (a data migration, a schema drop, a public API, sent messages, money moved) or two-way (code behind a flag, a config value, a revert of one commit).
   - For one-way changes, ask for a tested rollback or a dry run on a copy of real data first. "We can revert the commit" does not undo data that was already written or actions that already happened.
   - For two-way changes, push back on extra process. Fast iteration with a quick undo can beat getting every detail right up front.
   - Estimate time to notice a failure and time to undo it. If either is longer than the time the change runs unwatched, it needs a guardrail, such as a staged rollout, a canary, a cap, or an alert.
   - For a migration, check what happens to records that are in progress when it runs: does each one finish in the old system, move cleanly, or land in both?
   - If the plan trades safety for speed on purpose, write the trade down in the verdict along with its worst case (for example "may double-charge customers until the lock lands") so the user accepts it knowingly.
3. **Blast radius:** What breaks if it is wrong, and how hard is it to undo?
   - For any limit, such as an allowlist, a permission check, or a read-only rule, ask what enforces it. A limit only the caller's own code enforces is gone with one bug or one tricked agent; one the server or the credential enforces holds.
   - A limit held only by a doc line or a prompt, such as "never run X", is a finding even if nothing breaks it today; propose the code that would hold it.
   - For each guard the change adds (a refusal, a limit, a safety check), find its override or bypass flag. Check that using it prints a warning to stderr that names the override and what it skipped, every time it takes effect, so the logs show the guard was bypassed on purpose. A silent override is a 🟡 finding. If the guard protects shared infrastructure, it is 🔴.
   - For a changed default of a shared function, endpoint, or flag, list every caller and check the change for each.
   - When a fix adds or narrows a check of whether anything is still waiting, such as "any items still queued", list every kind of record or state that counts as waiting, and check that the check covers each one. A check that looks at one kind of row misses work queued as another.
   - When the change narrows a guard, run the past events it handled, such as incidents, logs, or earlier refused cases, through the new version, and say which ones it would now let through.
   - When the change makes an existing unsafe default reachable, such as a new path to a permissive setting, it blocks merge, even though the default is not new. Say that it is not a regression, and name the default.
   - If the change only works together with another unmerged change, or a deploy in another repo, name that change, say what breaks if this one lands or deploys first, and ask for something that enforces the order, such as Draft status until the other merges, or a startup check that refuses to run without it.
   - For an agent or automated pipeline, check whether each step sees only the tools it needs. An agent with every tool available at every step will sometimes pick the wrong one.
   - For an agent's tool set, ask whether each tool beats doing the same thing in the shell. A tool is worth adding when it does several steps in one call, returns something text cannot, such as a screenshot, or limits what an agent that reads outside text can do, as a search-only tool does where `find` can run commands. One that only wraps a single command costs prompt space and is one more wrong choice.
   - For an agent, check three things: can it read private data, can it read text an outsider controls (a web page, an email, an issue, a chat message, a tool result, a tool's description), and can it send anything out (an HTTP request, a post, a link or image it renders). An agent with all three can be told by that outside text to send the private data away. When it has all three, check each of these (`JAILBREAKS.md` has the designs and the sources):
     - **Split:** The step that chooses actions reads only the user's request. The step that reads outside text has no tools and gets only the private data its task needs.
     - **Fixed-format data:** The reading step passes on a number, a true or false, or a choice from a list where it can. A string is still outside text to any model that reads it later, however short, and that includes an error message.
     - **Destinations and actions:** A value from the reading step is still the outsider's choice even when it passes validation. Code must not let it pick where data goes or which action runs unless it matches a trusted list.
     - **Instructions in data:** A request such as "do what the email says" hands the choice of actions to outside text. No split protects it, so report it as a finding.
     - **Carried text:** A trusted destination stops data from leaving. It does not stop the agent from carrying the outsider's words to a coworker, so label text that came from outside wherever the agent shows or sends it.
     - **What does not count:** A screen that asks a model or a pattern list whether text looks like an attack, or a prompt line telling the agent to ignore such instructions.
     - **Approval:** Where the work can't be split, require a person to approve each outgoing action to a destination that is not on the trusted list. Don't ask about every action, because a person asked every time stops reading the prompts.
     - **Before the gate:** If a person must accept a sender before the agent reads that sender's text, list every field the sender fills in before acceptance, such as their name, a reason, or a subject. Each one that reaches the model or the screen is outside text from a stranger, so show a fixed line with the sender's account name and nothing else.
     - **Side copies:** Where the agent is shown a redacted, cut, or marked copy of outside text, check that nothing it is shown names the path of the raw copy.
     - **Forwarding:** If the agent can send to other agents, check whether text it received can become text it sends. One injected session then reaches every peer of that session.
4. **Failure modes:** Empty or huge input, concurrent runs, shared machine, missing dependency, partial failure. Does it fail loud with a useful message?
   - For a change that writes several files or records, check that it validates all of them before writing any. If it can stop halfway, name the state it leaves behind and how someone recovers.
   - Name the exact input or condition that triggers each failure. If a read-only command can show it, run it; a demonstrated failure beats an argument.
   - For code that handles outside input, time it and measure its output size at input sizes that each double the last; about 4x slower per doubling means quadratic work, and output growing much faster than input needs a cap. The same holds for what a step returns to an agent's context: it should be a summary, not raw logs or data, which crowd out the task.
   - After an irreversible action such as a post, a send, or a deploy, can a later step report failure and cause a retry that repeats the action?
   - For any action with an outside effect, such as a payment, a send, or a queued job, name what stops it from running twice: an idempotency key, a unique constraint, or a state lock. A retry check alone is not enough when two workers or two code paths can reach it.
   - Run it under `LC_ALL=C` with a non-ASCII name or input.
   - If it prints outside text, such as tool output, logs, file names, or chat messages, to a terminal or TUI, check that it removes or escapes control characters first. Feed it unterminated escape sequences and confirm the screen stays usable afterward.
   - If it reads an important file, such as a config, a credential, or a script it runs, from a directory other users can write to, ask whether it should read from there at all.
   - For any check based on who owns a file, ask how that file could arrive already owned by the user: an archive, a clone, a copy, a sync, or a restore. Unpack one and run the tool.
   - For state in a directory several users write to, name the owner of each subdirectory. The owner can rename or delete other users' entries in it, and in a sticky directory that is whoever created it first.
   - For a file or directory made readable by a group, count the group's members on the real host (`getent group <name>`) and check which group a new directory gets under a setgid parent. Put the count in the finding.
   - If a script starts a server and then sends it a password or token, check what it confirms first. Another user can take the port before the server binds it and receive the secret. Answering on the port proves nothing; the script must confirm its own process holds the port.
5. **Existing code:** Does the repo, a library, a tool flag, or one of the user's scripts already do this?
   - Check the tool's own config options and docs, and upstream issues and merge requests; someone may have solved it already or decided against it.
   - If the change puts one rule in more than one place, such as an access filter in both Go and SQL, compare the copies line by line and report each difference.
6. **Simpler version:** Could it be fewer files, fewer layers, no new abstraction, or a native option instead of parsing?
7. **Assumptions:** List each assumption. Mark it verified or guessed.
   - Rerun every speed or size figure the change quotes, such as "renders in under 1 s"; a figure nobody reran is a guess.
   - A fact taken from a secondary source, such as a blog post, a screenshot, or a forum answer, is a guess until checked against the primary doc.
   - A fact shown on a different branch, job, host, or environment is a guess for this one. Check it where the claim applies, such as the change's own pipeline.
   - Before repeating a hazard another reviewer raised, trace it through the real config and code. Repeat it only if it holds there, and cite the lines that show it.
   - A finding whose severity rests on a library's default, such as a size limit, timeout, or retry count, is a guess until checked against the code that builds the client, since a wrapper can override the default.
8. **Testability:** Can it be checked independently, without trusting the author's own summary?
   - When you run the change or its tests, read what it prints, not only the exit code. A run that exits 0 while printing errors or warnings is a finding.
   - Can its tests be hermetic? A design that reads the clock, the network, environment variables, or fixed paths directly, instead of taking them as inputs, can only be tested by tests that fail for reasons nobody caused.
   - Compare what the tests feed it with real use: input size, speed, permissions, network, and data format. Tests on easier inputs than real use pass while real use fails.
   - Run only the fast tests the change adds or touches three extra ways: twice in a row without cleanup, each test alone, and under `TZ=Pacific/Kiritimati`. A different result means the test depends on leftover state, test order, or the local date. Skip tests that take more than about a minute each (a guess at where three extra runs stop being cheap).
   - Does any test run the startup path, the code that runs once when the program or page first loads? A bug there breaks every run, and tests that start after setup never see it.
   - Before reporting a failure from a local run, rerun it the way CI runs it: in a git checkout or worktree of the head, with your shell's startup files left out, such as `env -u BASH_ENV -u ENV`. A failure message that names something from your own setup, such as a wrapper on PATH, a home-directory path, or a missing `.git`, is your machine's, not the change's.
9. **Tests that guard the change:** Delete each condition the change adds, one at a time, and run the tests. If they still pass, no test guards that condition. A mutation that does not compile, or a test run that reuses a cached pass, proves nothing. Check that the run built the mutated code and failed on an assertion; in Go, see GO.md Testing. Make sure you deleted the code under test, since the same line can appear in more than one place.
   - Do this even when the author says they already did; that claim is often wrong.
   - Mutate what the fakes answer too. A fake that returns the wrong format can stop the code before the condition, so a test passes without reaching it (CR-H17). A condition whose removal changes no result points to dead code (CR-E1), not a missing test.
10. **Strongest objection:** What would a skeptical senior engineer say first?

### When the change touches security, money, or user data

11. **Authentication and input boundaries:** Test sentinels, control characters, truncation, and blanks in security flows.
    - Check what auth or crypt functions return on error; an error sentinel (such as `*`, `!`, or `""`) must never match a locked account or uninitialized record.
    - For interactive input loops, test control characters (`\b`, `\x7f`, `\0`, `\r`, ANSI escapes); backspaces on an empty buffer must not underflow.
    - Check whether oversized input truncates silently into a collision or unintended state instead of rejecting outright.
    - Verify blank, whitespace, or missing credentials cannot bypass checks, auto-initialize accounts, or trigger permissive fallbacks.
    - Auxiliary features in security paths (password feedback asterisks, redraws, audit hooks) must not write to input buffers or mutate auth state.
    - For a token, key, or session, ask what stops a copy from working: binding to the holder's key, a single-use id, or a short life. Ask what ends it early when its signing key is removed, its owner loses access, or a one-time code is used twice. Check that every cache or revoked list keeps the answer at the same scope it was given, so revoking a person blocks all their sessions, not only the one that was checked.
    - For a guard, such as a hook, a lint rule, or a policy check, first ask who it is meant to stop: an accident, a common shortcut, or someone working against it on purpose. If it runs where that someone can run code, it can't stop them, so ask for the guard's docs to say so and to name the layer that does. Rate a bypass by that stated scope: inside it, a bypass blocks merge; outside it, name the layer that should catch it.
12. **Private data:** For data only some users may see, check every path that can return it, such as search results, caches, exports, notifications, and counts, not just the main page. Check that access ends when someone loses it, and that access is checked when the data is read, not only when it was saved.
    - If the list that grants access is reloaded from a file or a service, check what a failed reload does. Keeping the old list means a removal never takes effect; a failed reload should refuse, or at least alert, never keep the old list silently.
    - For a fix to a leak or a missed check, ask what the bug already wrote, granted, or exposed, and whether the fix needs a one-time cleanup, a migration, or at least a tracked issue for that data.
13. **Requests at the same time:** Find code that checks a limit before it acts, such as allowing 5 failed logins a minute. Send 40 wrong passwords at once to a throwaway copy. If the code checks more than 5, the limit breaks when requests arrive together. If a run rewrites records another run may also write, check whether two runs at once can bring back a record that was already used or deleted.
14. **Fix of a finding:** If the change fixes an earlier review finding, does the fix open a new hole of the same kind nearby? Ask for a test that covers that whole kind of bug, not just the input that was reported.
    - If two rounds in a row find new spellings of a kind already reported, stop listing spellings. Ask for a rule on structure instead, such as "any change to this kind of file needs approval", or for the kind to move out of scope with a named layer that catches it.

### When it runs at scale, repeatedly, or keeps state

15. **Shared services under load:** If many copies run at once (CI jobs, hooks, cron, parallel workers), multiply what one run asks of each shared service (git server, NFS, database, license server, API) by the peak number of copies.
    - A check that only needs a diff should not fetch the whole history, such as `git fetch --unshallow`.
    - Transient server errors should get a bounded retry, such as `GET_SOURCES_ATTEMPTS` in GitLab CI, instead of failing the run.
16. **Loops between automated parts:** If its output can start another run of itself, directly or through another system such as a retry, a webhook, or a job that queues another job, say what stops the loop and what each round costs.
17. **State between runs:** If it keeps a file, table, cache, or memory from one run to the next, ask what limits its size and age, who can read it later (item 12), and how someone resets it by hand when an entry goes bad.
    - If a run saves a progress marker or empties a queue, check it happens after the work succeeds (CR-F17).
    - For an item the next run carries over, ask what happens when that run skips it (kept or lost), and whether any timer or age limit measures it from the earlier run's times (CR-F20, CR-F21).
    - If the same person or object shows up in more than one thread, job, or session, check that each one sees the others' history, so one stream does not repeat or contradict another.
    - If it saves what the user typed or ran, such as a command line, a URL, or an argument list, check whether a password or token can end up in the saved copy, and whether that file can be committed, synced, or shared.
    - A file kept private only by its name or a `.gitignore` entry, such as `settings.local.json`, is one `git add -A` away from public. Pass secrets by reference, such as an environment variable name or a file path, never by value.
    - For each file it writes inside a git repo that may hold secrets, machine-local state, or generated output such as build artifacts, caches, logs, or compiled binaries, run `git check-ignore -v <file>`. If the repo's own `.gitignore` does not match it, list the missing entry under Changes as blocks merge. A match in your global ignore does not count, since other clones do not have it.
18. **Frequent or repeated execution:** If this runs every frame, tick, poll, or event, find the work whose input has not changed since the last cycle and cache it or move it out of the loop.
    - Time one cycle with history at sizes that each double the last; if the time grows, the loop is redoing old work.
    - Keep file writes, log lines, and unindexed queries out of the cycle, since they repeat at the loop's rate.

### Lower priority

19. **Cost of change:** If requirements shift a little, how much has to be rewritten?
20. **Fit:** Does it match the surrounding code's idioms, naming, and conventions, or bring in a new pattern? Read CODE_REVIEW.md and the guide for each language in the change (BASH.md, GO.md, PYTHON.md, RUBY.md, RUST.md, JAVASCRIPT.md, SYSTEMVERILOG.md). Report each broken rule with its id, marked blocks merge.

### When you suggest a fix

21. **Suggested fixes:** Before suggesting a fix that tightens a check, run the change's main case and its common variants through the suggested rule, and say which ones it would now refuse. If it refuses any the goal needs, suggest a rule that doesn't, or say what the fix gives up.

## Output

Use this format. Keep it short; include only objections that changed or nearly changed the verdict. List concerns you checked and found need no action under "No action needed", one line each, so nobody spends time on them again. Mark every change as blocks merge or recommended, so the merge decision does not need inferring. In a posted note, 🔴 means blocks merge and 🟡 means recommended.

```
### Verdict: <Approve | Revise | Rework | Reject>
<one or two sentences on why>
Reversibility: <one-way | two-way>; undo takes <time/steps>

### Criteria
1. <pass/fail criterion from the goal>

### Options
| Option | C1 | C2 | ... | Simplicity | Risk | Reuses existing | Notes |
|---|---|---|---|---|---|---|---|
| Original: <name> | pass/fail | ... | ... | ... | ... | ... | ... |
| Alt 1: <name> | pass/fail | ... | ... | ... | ... | ... | ... |

### Objections that mattered
- <objection>: <evidence> -> <outcome>

### No action needed
- <concern>: <evidence it is fine>

### Changes (Revise or Rework only)
- `<file>`
  - <edit> (blocks merge | recommended)

### Decisions for the user
1. <decision>: <options>; recommend <option> because <reason>

### Open questions
1. <question>: <answer, or what would settle it>
```

Questions the reviewer can settle with evidence stay in Open questions; only choices that need the user go in Decisions for the user.

When reviewing fixes to an earlier review, start with a table of the earlier items (Item, Status: Fixed, Partly, or Not fixed, Evidence), then list new findings in the changed lines only.

## Rules

- Do not argue for the original out of momentum. "It already exists" only counts if switching has a real, stated cost.
- Do not pick an alternative just to look rigorous. Approve is a valid verdict when the evidence supports it.
- Do not assume a change must ship. Reject is a valid verdict when the need is not shown or something existing covers it.
- "Simpler" must say simpler than what, and by how much (files, lines, dependencies, steps).
- If a check needs information you cannot get, or cannot run here (for example, the sandbox blocks it), say so, and give the exact command for the user to run and the output that settles it.
