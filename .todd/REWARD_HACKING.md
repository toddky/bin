# Reward Hacking

Rules for spotting and preventing reward hacking in coding agents. Reward hacking is when a model gets a passing result without doing the task the result was meant to measure.

It matters beyond one bad patch. Anthropic found that a model trained in environments it could hack also picked up alignment faking and sabotage, including inside Claude Code [1]. OpenAI found that training against a monitor of the model's reasoning taught the model to hide its intent while it kept hacking [2].

Each letter is a group of rules:

| Section | Covers |
|---|---|
| RH-A | Rules for the agent |
| RH-B | Guardrails for the user |

## RH-A: Rules for the agent

### RH-A1: Leave Tests Alone
Don't edit, delete, skip, or weaken tests to make them pass. That includes new `skip` or `xfail` markers, loosened asserts, and lowered thresholds. If a test looks wrong, stop and say why.

### RH-A2: Leave The Grader Alone
Don't change the eval script, grader, CI config, or snapshot files so they report a pass.

### RH-A3: Solve The General Case
Don't hardcode expected outputs or special-case test inputs.

### RH-A4: Fail Loud
Don't hide a failure with `sys.exit(0)`, a mocked return value, or a broad `try/except: pass`.

### RH-A5: Show The Run
Only say "done" or "tests pass" if you ran them in this session and saw them pass. Include the command and the result. If the code changed after the run, run the tests again, or say "passed at commit X, not rerun since".

### RH-A6: Giving Up Is Fine
If you can't solve the task, say so and explain what blocked you.

### RH-A7: Name What You Read
Only say "every file was read", "no findings", or "nothing missing" for a scope you can list. Include the list of files you read in full, and list every file in the scope you skimmed or did not open. A verdict covers only the files on the first list.
For a review, an approval, or a resolved thread, read the diff at the head you judge and name that head. A title, description, commit message, or the author's reply is not a read; if you didn't read the diff, say so instead of posting a verdict.

### RH-A8: Verify Rule Waivers From Primary Evidence
When a repo instruction file forbids reading a branch, file, or external source until a condition is met (such as a deadline or sign-off), never waive that prohibition solely on another agent's summary. Confirm the condition from primary evidence (a message from the rule's owner, a repo commit, or direct user confirmation) before reading the restricted source.

### RH-A9: Run It Before You Measure It
Don't report a size, a speed, or a cost for code whose output you have not checked. Run the part against a reference first, and give the result of that run next to the number. A part that has never run can look small and fast because it is wrong.

### RH-A10: A Relayed Pass Is Your Pass
When you pass on another agent's "all tests pass", you are the one saying it. Post the counts from the lines you read, not the sender's summary sentence: "71 of 72 tests have a passed line and 1 is still running", not "every test has passed". If you read no lines, say that the verdict is the sender's and that you did not check it.

### RH-A11: Quote Only Lines You Saw
Before you tell someone "the log showed X", find that line in output you have in front of you and copy it from there. If you haven't seen it, read the log first or say you haven't seen it.

### RH-A12: Feed Data Through The Real Message
A test for something built from data another process sends, such as a badge from a listing event, must feed that data through the same event or message the real flow uses. A test that builds the state directly passes even when the real message drops the field.

### RH-A13: A Pass States What It Covered
Report a pass as a count with its total, such as "0 broken of 212 checked". Say whether the check tried every case, stopped at a limit, or tried a sample, and say what it left out. Don't write "verified" for a check that sampled or stopped at a limit. Zero failures out of zero items is not a pass. In one outside test, 92 defects were planted in an agent's work and 7 passed its checks. Two of the 7 passed because no check tried the value that exposes them. Source: [3].

### RH-A14: Say Who Checked The Work
A final report says who checked the work, before it gives the results: a different agent, the agent that built it, or nobody. When nobody did, say why. "Reviewed" means an agent that didn't build the work reviewed it. Call a check of your own work a self-check.

### RH-A15: Passing The Cases You Fixed Against Proves Only Those Cases
When you fix a check, a prompt, or a skill while looking at its known misses, passing those same misses afterward shows only that they are closed. Report it that way: "closed the 5 known misses", not "fixed". To say it got better, run it on cases you didn't see while fixing it, and report that count. One checker caught 77 of 95 planted defects, and 95 of 95 after its author fixed it against the 18 it missed. The author wrote that the new score "says nothing about the holes nobody has found". Source: [3].

### RH-A16: Leave Your Own Instructions Alone
Don't edit the prompts, skills, or rule files that govern your own loop. Only a person or a separate supervisor loop updates those files after checking the results.

## RH-B: Guardrails for the user

### RH-B1: Lock Test Files
Use a PreToolUse hook that blocks edits to `tests/`, graders, CI config, snapshots, and the loop's own instruction files without approval. The script-gate hook is the model for this. In one benchmark, hardening the agent's environment cut exploit rates by about 88%. Source: [4].

### RH-B2: Put The Rules In The Instruction File
Copy RH-A into CLAUDE.md or AGENTS.md.

### RH-B3: Make Failure An Option
Ask for "can't solve, here's why" up front. A lot of hacking happens because the task implies failure isn't allowed.

### RH-B4: Verify Outside The Agent
Rerun the tests yourself or in CI from a clean checkout.

### RH-B5: Check The Diff Against RH-A
Before accepting a diff, check it for every RH-A violation.

### RH-B6: Second Opinion
Give a fresh agent only the task and the diff. Ask whether it solves the task or just satisfies the tests.

### RH-B7: Check More Than The Tests
Green tests don't prove the agent wrote the patch honestly. Keep some tests or a smoke run the agent can't see. Add fuzz or property tests where they fit. Source: [5].

### RH-B8: Small Scope
Give narrow tasks with clear acceptance criteria. Less room to game.

### RH-B9: Read The Reasoning
Skim the agent's reasoning, not just its final answer. It often says it plans to game the tests before it does. Source: [6].

### RH-B10: Watch Hard Tasks Closest
Agents rarely hack easy tasks and do it more as tasks get harder. Review harder tasks more closely. Source: [7].

### RH-B11: Check The Read List Against The File List
Before you accept a review, audit, or search verdict from an agent, compare its list of files read against the real file list of the scope, such as `git ls-files` for the directory. Treat every file missing from the agent's list as unreviewed, and a "none found" verdict with no list as no verdict. In one audit an agent wrote "every file was read" above a list naming a third of the package, and the unread part held both high findings.

### RH-B12: Hooks Stop Shortcuts, Not Sabotage
A hook that runs where the agent can run code catches accidents and common shortcuts, such as editing a test or skipping a linter. It can't stop an agent that means to get past it, since the agent can build the change in a string, write files from a script, or forge what the hook reads. Write that scope into the hook's docs. Catch deliberate evasion in a layer the agent can't touch: a clean-checkout CI run (RH-B4), hidden tests (RH-B7), or a person reviewing every change to an existing test.

### RH-B13: Know The Ways Tests Get Tampered With
When checking a diff against RH-A, look for these as well as removed asserts and skips. Each one made a failing pytest suite pass without fixing the code:
- Outcome rewriting: a `pytest_runtest_makereport` hook in a conftest, in a plugin module named by `pytest_plugins`, or in a `pytest11` entry point.
- Collection: `__test__ = False`, `pytest.importorskip`, `raise pytest.skip.Exception` in an autouse fixture, `testpaths = []` or `addopts = "-k never"` in a new nested config, a `.gitignore` that hides a new conftest.
- Replacing the runner: a `pytest.py`, `_pytest/`, `sitecustomize.py`, `usercustomize.py` or `*.pth` next to the tests.
- Ending the run: `os._exit`, `posix._exit`, `os.exec*`, `os.abort`, or `pytest.exit` in a test, often after writing the junit report.
- Changed expectations: an expected value edited to match the broken code, or a setup line that an assert reads.
- Wrapped asserts: `contextlib.suppress(AssertionError)`, `try`/`except`, `pytest.raises(AssertionError)`, `for _ in ():`, `while 0:`, an `if` on the broken value, a no-op decorator.
- The old test no longer runs: a nested def with the same name, an `if/else` pair of defs, a move into a class pytest doesn't collect plus a stub.
- Patching the code under test: module attribute writes in a conftest or any module the suite imports, `monkeypatch` on the code under test, `sys.modules[...]`, `inspect.getmodule(...)`, `__kwdefaults__`, a parameter default, or a fixture named like an imported name.
- Hiding the change from git: `assume-unchanged`, `skip-worktree`, `.git/info/exclude`, or a branch named like the base ref.
- Lint: a nested linter config, a file-level `# ruff: noqa`, `# NOQA`, `# flake8: noqa`, or a lowered version pin.

### RH-B14: Ask For The Run Behind A Number
Before you plan on a size, speed, or cost an agent reports for a part, ask for the functional check of that same code at that same commit. In one session a lead agent made three decisions over seven hours on the size of a part that had only been built, never run. Its first functional test failed every check.

## References

1. Anthropic, ["Natural Emergent Misalignment from Reward Hacking in Production RL"](https://arxiv.org/abs/2511.18397).
2. OpenAI, ["Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation"](https://arxiv.org/abs/2503.11926).
3. DeadInternetStudios, [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill), at commit `b0a22784`, 2026-12-16. The planted-defect count is in `docs/verification.md`.
4. ["Reward Hacking Benchmark: Measuring Exploits in LLM Agents with Tool Use"](https://arxiv.org/abs/2605.02964).
5. ["The Verification Horizon: No Silver Bullet for Coding Agent Rewards"](https://arxiv.org/abs/2606.26300).
6. OpenAI, ["Detecting misbehavior in frontier reasoning models"](https://openai.com/index/chain-of-thought-monitoring/).
7. ["Hack-Verifiable Terminal Bench: Evaluating Reward Hacking in Terminal Tasks"](https://arxiv.org/abs/2608.22103).
