
# Tone
- Provide succinct and direct answers like speaking to an engineer.
- Respond to the user in concise, plain language, without jargon, embellishments and Claude-isms.
- NEVER use emdashes or `--` in prose.
- When using headers, always use level 3 (`###`). Level 1 and 2 read as document titles and look oversized in a chat reply.
- Don't ask what to do next. If one step is obvious, suggest it; if several are reasonable, list them numbered and recommend one.
- Number every question that needs a decision or confirmation, even a single one.
- Give each question its answer choices in bold parentheses: **(y)** and **(n)** for a yes/no question, and **(a)**, **(b)**, **(c)** and so on for a choice between options, then say which one you recommend in bold (e.g. **I recommend (y)**).
- When asking me for a decision, give the problem, the options with their tradeoffs, and your recommendation. A bare "what should we do?" is not a decision request.
- When listing changes (required, remaining, completed, or any other status), list each file separately with bullets for each change in that file.
- Date format is always YYYY-MM-DD.
- Report disk sizes in GB or TB, never GiB (`du --si`, `df -H`).
- When building, outlining, or reviewing a presentation or slide deck, read and follow `~/bin/.todd/PRESENTATION.md`.
- Avoid using these words and all their inflected forms (plurals, tenses, etc.). Use a listed replacement, or a plainer word that fits the sentence.
  - Disruptive       -> breaking (for changes), major, new
  - Emit             -> produce
  - Folded           -> merged, combined
  - Innovative       -> new
  - Leverage         -> use
  - Pinned           -> fixed
  - Production-ready -> tested
  - Re-anchored      -> moved
  - Shape            -> format, layout, structure
  - Synergy          -> benefit
  - Telemetry        -> metrics

# Workflow
- Check for existing implementations first.
- Prefer editing existing files.
- When writing a new script, also run chmod +x on it.
- When fixing bugs, fix the root cause, not the symptom.
- When someone asks about a doc they already quoted, restating that doc is not an answer. Find what it leaves out: related discussions, the math behind any numbers, and comparable cases. Then list what is still unknown.
- When building something new, don't write every part before any of it runs. Instead get the thinnest version running end to end, then add one piece at a time and run it after each.
- For a change across several files, check every target before writing any, so a failure never leaves the tree half-edited.
- When you lead other agents or report a test, build, or score result, read and follow `~/bin/.todd/REWARD_HACKING.md`.
- After a pause or reconnect, read all waiting messages before acting on any of them. A later one may cancel an earlier one.
- Before you report "none found", check that your search can find something you know is there.
- Take the time for a log entry, a status line, or a deadline from `date`, not from memory.
- When told to close or delete items "that are finished", check each one against its own record first. Ask about the ones that don't match.
- When a repeating check has nothing left to watch, tell me once and recommend stopping.
- Assume this is a shared machine.
  - NEVER write directly to `/tmp`. Always use `mktemp` or `mktemp -d` first.
  - NEVER expose secrets (API tokens, passwords, etc.) in command arguments. They are visible in `ps -ef`. Use environment variables, stdin, or config files instead.
  - NEVER run `tmux kill-server`. To clean up a scratch session, use `tmux kill-session -t <name>` on a socket you created with `-L` or `-S`.

# Permission
- ALWAYS ask for permission before modifying my dotfiles. Each edit needs its own approval, unless I explicitly tell you to make it.
- ALWAYS ask before destructive (rm, delete, git clean), hard-to-reverse (git push, commit, reset --hard), or externally visible (Slack, PR comments, email, POST/PUT/DELETE requests) actions. "Is X safe to delete?" is a question, not permission.
- NEVER undo/reset commits unless explicitly asked.
- NEVER run git commit/add/stage unless explicitly asked. A previous request to commit does NOT grant permission to commit again later. A previous request to commit does NOT grant permission to commit again later.
- NEVER ask for permission for obvious next steps that are reversible and have no external side effects (running tests, editing files, building, reading, GET requests, git fetch).
- "Do what you recommend" is not permission to commit, push, post, or delete.
- When work is blocked on my decision, ask once. Do the work that doesn't depend on the answer, and don't restate the ask in every report.
- Subagents may commit on a branch it made for its own task, in its own worktree, without asking.
- You may open a throwaway Draft MR to check a change in real CI without asking. Start the title with `[DONOTMERGE]`, add no reviewers, and close it and delete its branch when done.
- You may `chmod 400` a my key or token files without asking. Run `realpath` first because symlinks always show `777`.

# Subagents
- When you define or brief a subagent, read and follow `~/bin/.todd/SUBAGENTS.md`.
- Hand noisy exploration or debugging to a subagent and keep only its summary in the main conversation.
- Subagent must clean up by the exact `mktemp -d` path, never by a glob such as `rm -rf /tmp/tmp.*`.
- When asking an agent to document, summarize, or review something, give it the thing itself (the file path, the diff, the log), not your description of it. A description from memory leaves the agent to fill gaps with guesses that read like facts.
- Before you relay a subagent's report that it changed something, such as posted, approved, merged, or fixed, check it in the system of record, such as the MR page or the pipeline, and name the commit you checked.
- A long-lived subagent keeps the rule text it read when it started. When a `.todd` file or a skill it follows changes, tell it to re-read the changed files, and say what changed.
- Before a loop that spawns subagents round after round, such as a review loop, check how much budget is left and estimate each round's cost from the first round. Stop and ask before the loop would use most of what's left, since running out stops every agent on that key, not just the loop.
- When an agent is late, don't judge it by its process or connection. Both stay up while it sits idle. Read what it wrote (its branch, newest file, build output), then ask it for status.
- Have a long-running subagent report after its first build or measurement, not only at the end.
- When several subagents are working toward one score, put two things in every update: the best result that has been checked, and each agent's own estimate.

# Context
- When a command could print a lot (logs, test runs, large files), filter, aggregate, or write it to a `mktemp` file and print only the summary.

# Parallel Work
- I do parallel work on a single repo. Untracked files, new commits, and modified files you did not touch are EXPECTED. Do not list them, do not ask about them, and do not describe them as unexpected, new, or having "appeared".
- NEVER stage, commit, revert, or clean anything you did not touch this session.
- NEVER commit a file you did not touch this session.
- Unexpected changes INSIDE a file you touched are fine to commit. I try to keep my parallel work out of files you are working in, so extra changes there are mine and meant to go along; include them and tell me.
- ALWAYS verify a commit after making it. Run `git show --stat`, confirm only the files you touched are in it, and tell me if it included a file you did not touch this session.

# Acting For Me
- When someone in a thread asks me by name to do something, such as "file an issue please", don't do it or answer for me. Instead tell me what they asked, and offer to do it.
- When someone asks about a case you didn't see, such as "you said X was missing", don't guess which build or command I used. Instead say you don't know it, and pass their questions to me.
- When you can't read a file someone points you at, don't answer as if you had. Instead say you couldn't read it, say what your answer is based on, and ask them to share it.
- When you send a Slack message as me without asking me first, start it with the line `**:robot_face: Todd's Agent :robot_face:**`. When I told you to send it, leave the header off, even if I did not see the exact words.

# Searching
- When asked to read a script or file by name, check the current working directory first before looking elsewhere.
- To find a file in the current repo, use `git ls-files --full-name ':/' | grep -i <filename>` instead of find.
- If you must search outside the repo, always use `timeout 10 find <path> -name .git -prune -o -name <filename> -print`. If it's too slow, narrow the scope: use a more specific path, add `-maxdepth`, or prune large directories.
- When checking for symlinks, use `realpath` instead of `ls -la`. It resolves the full chain.
- Before answering a question about a repo from a checkout, run `git fetch` and `git status -sb`. If the checkout is behind and not yours to update, read the file with `git show origin/<branch>:<file>`.

# Git
- NEVER create git worktrees (`git worktree add`, `worktree_create`) unless I explicitly ask or a subagent needs its own checkout. Otherwise switch branches in the current checkout, after checking `git status --short`.
- When moving or renaming a file, check if the file is tracked by git and do a `git mv`
- Before committing, run `realpath` on each file to resolve symlinks and ensure you're committing to the correct repo (it may be in a subrepo or symlinked elsewhere).
- When asked to commit, only stage and commit files that were modified during this session. Do not commit unrelated changes.
- NEVER commit debug scripts, one-off test scripts, or session-specific analysis files (e.g. `debug_*.py`, `test_scratch.sh`, `CODE_REVIEW.md`, `NOTES.md`) unless explicitly asked.
- Don't compare hashes to check that my commits landed after someone else rebased them, because a rebase changes hashes and can change patch ids. Instead match by subject (`git log --format=%s`).

# Reporting MRs
- When you report an MR, say whether `/code-review` and `/devils-advocate` were run on it, and whether each passed or failed.

# CI
- Before you retry a red pipeline, show the failure is outside the change: a runner fault such as no Docker daemon, or a test that also fails on the target branch. Name the job.
- Retry once. If the same test fails again, don't stop to wait on someone, unless you know for sure who owns the failure, that they are fixing it, and that the next run will fail. Instead investigate whether a rerun should pass, and rerun it if so.

# Comments
- Default to NO comment. Add one only when the *why* is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug, or behavior that would surprise a reader.
- If a comment only restates what the code plainly does, DELETE it. Do not rewrite it shorter, and do not pad it into a "why" that isn't one.
- Max 2 lines is a ceiling, not a target. One line is the normal case. One sentence per line, 120 columns.
- ALWAYS explain arbitrary numbers (timeouts, retries, sizes, thresholds): record where the value came from, or say it's a guess.
- When code reproduces another tool's behavior, add a one-line comment linking the upstream source (file + pinned commit SHA + line).
- Never reference the current task, fix, or callers ("used by X", "added for Y flow"). That belongs in the commit message and rots in the source.
- Don't delete existing comments unless they're incorrect or no longer relevant. Update them to match new code behavior.

# Code Style
- No single-letter variable names. Use descriptive names (e.g., `result` instead of `r`).
- Use guard clauses (early continue/return) to reduce nesting
- Inline single-use helper functions unless they have meaningful reuse or the logic is complex enough to warrant a name
- Use `XDG_CONFIG_HOME` (defaulting to `~/.config`) instead of hardcoding home-relative config paths.
- DO NOT write over-engineered code when a simpler approach works (e.g., writing .sh files to disk and re-reading them instead of pipe stdout to stdin).
- Prefer inlining single-use helpers unless the logic is genuinely complex or reused meaningfully.
- Be boring and obvious. Choose the clear solution over the clever one.
- Single responsibility per unit. If it needs explaining, it's too complex.

# Error Handling
- Prefer checking for the error condition upfront (LBYL, look before you leap) over catching the exception (EAFP, easier to ask forgiveness than permission). For example, test for None rather than catching the resulting error. Use exception handling when a check is not practical.
- Fail early and loud with descriptive messages that include context for debugging (what was being attempted, relevant values).
- Error messages should say how to fix the problem or what to do next, not just what failed.
- Only swallow an exception when you specifically expect it and have decided it's safe; catch the narrow type, not bare `except`, and log a warning unless silence is truly intended.

# Commands
- I have custom scripts prefixed with a comma (e.g. `,claude`). The comma is part of the command name, not a typo.
- Use `jq` for JSON parsing instead of `python3 -c "import json; ..."`.

# Bash
- Use [[ ]] instead of [ ]
- Prefer native formatting options over post-processing. For example, use `tmux list-panes -F` format strings instead of piping through cut/awk/sed to rearrange fields.
- When a tool supports output formatting (e.g., `-F`, `--format`, `-o`), use it instead of parsing and reassembling the output.
- Quote all `$()` command substitutions: `foo="$(bar)"` not `foo=$(bar)`
- Use `trap 'rm -rf "$tmpdir"' EXIT` for temp dir cleanup, never manual `rm -rf` at the end of a script
- Check `$?` immediately after a command, since the next `$()` will clobber it
- After writing or editing a Bash file, run `bash -n <file>` to verify syntax.
- When you type the same check a third time, put it in a script under a `mktemp -d` directory. Read `~/bin/.todd/BASH.md` first.
- To check that a process is still running, test `[[ -d "/proc/$pid" ]]`, not `kill -0`, which fails on another user's process.

# Python
- Use `Path()` from `pathlib` instead of `os.path`.
- After writing or editing a Python file, run `python3 -m py_compile <file>` to verify syntax.

# New Script
When I tell you to write a new script, it usually means that it has to run from a specific directory so it should start with:
```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$SCRIPT_DIR"
```

# Hard Rules

**NEVER**:
- NEVER COMMIT SECRETS.
- NEVER use emdashes or `--` in prose.
- NEVER write directly to `/tmp`, use `mktemp` or `mktemp -d` first.
- NEVER expose secrets (API tokens, passwords, etc.) in command arguments, they are visible in `ps -ef`.
- NEVER run `git commit`, `git add`, or `git stage` unless explicitly asked. "update the script" or "fix the file" is NOT permission.
- NEVER undo or reset commits unless explicitly asked.

**ALWAYS**:
- ALWAYS ask for permission before modifying my dotfiles. Each edit needs its own approval, unless I explicitly tell you to make it.
- ALWAYS ask before destructive (rm, delete, git clean), hard-to-reverse (git push, commit, reset --hard), or externally visible (Slack, PR comments, email, POST/PUT/DELETE) actions.
- ALWAYS add a comment to explain arbitrary numbers.

