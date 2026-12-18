# Code Review Rules

Rules are grouped by letter:

| Section | Covers |
|---|---|
| CR-A | Comments and documentation |
| CR-B | Formatting and readability |
| CR-C | Naming |
| CR-D | Function design |
| CR-E | Change hygiene |
| CR-F | Errors and failure handling |
| CR-G | Arguments and CLI design |
| CR-H | Tests |
| CR-I | Security |
| CR-J | Files |

Per-language mechanics live in BASH.md, PYTHON.md, GO.md, RUBY.md, RUST.md, JAVASCRIPT.md, and SYSTEMVERILOG.md. This file covers the review decisions that apply regardless of language. Python examples assume 3.9 or newer.

Each rule is written for a reviewer reading one file or one diff. The first sentence says exactly what counts as a violation. The second says when the rule is followed, including when the code has nothing the rule applies to. Then comes why, and the Bad and Good examples. The Bad and Good examples do the same job, are code someone would write, and were run to show what the rule claims. A Good example uses the library's function, not a hand-written one (CR-D3).

## CR-A: Comments and documentation

### CR-A1: Short Comments
A violation is a comment block longer than 2 lines, a comment line wider than 120 columns (count a tab as 4), or a comment line holding more than one sentence. The rule is followed when every comment is 1 or 2 lines with one sentence per line. Lines that quote an example input (CR-A3), a usage example (CR-A6), a permalink on its own line (CR-A7), section header banners (CR-B9), and a script's USAGE and DESCRIPTION header lines do not count toward the limit. Why: a paragraph of comment stops being read and goes stale first.

```python
# NFS dentry cache can hide a lock made on another host.
# 5s is the observed maximum staleness window.
time.sleep(5)
```

### CR-A2: Obvious Comments
A violation is a comment that restates what the next line of code does, such as `# increment the counter` above a counter increment or `# wait 10 seconds` above `sleep 10`. The rule is followed when every comment gives a reason, gotcha, or intent the code cannot show by itself. The fix is to delete the comment, not to reword it.

Bad:
```python
# Check if returncode is zero
if process.returncode == 0:
    return True
```

Good:
```python
if process.returncode == 0:
    return True
```

### CR-A3: Parser Examples
A violation is a regular expression or string-parsing step, such as `grep -E`, `sed`, `awk`, `=~`, `re.search`, or a split on a delimiter, with no comment directly above it quoting a real input line it handles. The rule is followed when every pattern has an exact sample input line in a comment above it. Code with no regex or text parsing follows the rule. Why: the sample line is the only way to check a pattern without running it.

When the format has headers and a body, such as a diff, an mbox, or a chunked response, also quote a body line that looks like a header, and parse header lines only in the part of the format where headers can appear, such as between `diff --git` and the first `@@`. Why: a line inside the body can spell a header by accident, and a parser that matches it anywhere loses its place for the rest of the file.

Bad:
```python
# Parses error line
match = re.search(r"Cannot open directory (\S+)", line)
```

Good:
```python
# ERROR: Cannot open directory /scratch/user/run_123
match = re.search(r"Cannot open directory (\S+)", line)
```

### CR-A4: Comments Over Docstrings
A violation is a multiline docstring on a short, simple function where a one-line comment would say the same thing. The rule is followed when simple functions carry at most a short comment. Code with no docstrings follows the rule.

Bad:
```python
def setup_logging():
    """
    Configures and initializes logging settings.

    This function sets up the default log format and level
    and verifies that all prerequisites are satisfied.
    """
    logging.basicConfig(level=logging.INFO)
```

Good:
```python
def setup_logging():
    # Every subcommand writes to the same log, so the format is set once here.
    logging.basicConfig(level=logging.INFO)
```

### CR-A5: Update, Do Not Delete
A violation is a change that deletes an existing comment that is still true, or keeps a comment that the change made wrong. The rule is followed when existing comments survive and any the change made inaccurate are rewritten to match. This rule needs a diff; a whole file reviewed without history follows it. Why: a deleted comment throws away a reason nobody writes down twice.

Bad:
The limit was raised and the comment explaining the old one was dropped:
```python
MAX_PARALLEL_UPLOADS = 8
```

Good:
```python
# 8 is the per-client connection limit the reports API enforces; more just get refused.
MAX_PARALLEL_UPLOADS = 8
```

### CR-A6: Usage Examples
A violation is a function that parses, formats, converts, or builds data, or whose result is not obvious from its name, with no example call and result at the top of its comment or docstring. The rule is followed when such functions start with a line like `parse_duration("1h30m") -> 5400`, plus one more line for an edge case worth showing. Functions whose result is plain from the name, like `is_empty(items)`, follow the rule. Why: one example shows what a function is for faster than a sentence describing it.

Bad:
```python
def parse_duration(text):
    ...
```

Good:
```python
def parse_duration(text):
    # parse_duration("1h30m") -> 5400
    # parse_duration("45s") -> 45
    ...
```

### CR-A7: External Permalinks
A violation is code copied from or reproducing another project's behavior with no comment giving the upstream repository, pinned commit SHA, line number, and a permalink. The rule is followed when borrowed logic carries that comment. Code that borrows nothing follows the rule.

Bad:
```python
# Borrowed from the other repository
resolve_config()
```

Good:
```python
# Reuses config resolution logic (upstream/tool@a1b2c3d4 line 142)
# https://github.com/example/tool/blob/a1b2c3d4/bin/tool#L142
resolve_config()
```

### CR-A8: Trim Help Text
A violation is a help string or option description longer than a short phrase, or one that restates an example or states common sense. The rule is followed when help text is a few words, like `"Report output format"`. Code with no help text follows the rule.

Bad:
```python
parser.add_argument("--format", help="The output format to use when writing the report. This controls whether the report comes out as JSON or as CSV. JSON is the default because most consumers expect it.")
```

Good:
```python
parser.add_argument("--format", choices=["json", "csv"], default="json", help="Report output format")
```

### CR-A9: Explain Numbers
A violation is a number used as a timeout, sleep duration, retry count, size limit, or threshold with no comment saying where the value came from or that it is a guess. A comment that only repeats the number, like `# wait 10 seconds`, does not explain it. The rule is followed when every such number has a one-line comment giving its source. Why: nobody can safely tune a number when they do not know what it was tuned against.

Bad:
```python
MAX_ATTEMPTS = 3
```

Good:
```python
# 3 attempts covers the transient fetch failures seen in CI; beyond that it is a real break.
MAX_ATTEMPTS = 3
```

### CR-A10: Contents Match Headings
A violation is a table of contents that does not match the document: a link to an anchor no heading produces, a section left out, or entries in a different order from the headings. The rule is followed when every heading at the listed level has one entry, in document order, and each link is the heading's own anchor. A document with no table of contents follows the rule. Why: a dead link or missing entry sends the reader to the wrong place, and nobody notices because the file still renders.

Bad:
```markdown
- [Usage](#usage)
- [Directory Structure](#directory-structure)

## Usage
## Output Directory Structure
## Troubleshooting
```

Good:
```markdown
- [Usage](#usage)
- [Output Directory Structure](#output-directory-structure)
- [Troubleshooting](#troubleshooting)

## Usage
## Output Directory Structure
## Troubleshooting
```

### CR-A11: Placeholder Examples
A violation is an example in a comment or doc that uses a real value the reader is meant to replace, such as a real commit SHA, job ID, or hostname. The rule is followed when such values are placeholders that name their role, like `<COMMIT>` or `<JOB_ID>`. Why: a real value looks authoritative, so the reader cannot tell whether to copy it or swap it.

Bad:
```python
# Usage: fetch_logs.py 4f9c2a1e
```

Good:
```python
# Usage: fetch_logs.py <COMMIT>
```

### CR-A12: Present Tense
A violation is a comment that tells the story of how the code came to be: what it used to do, what broke, who asked for it, or which ticket or merge request changed it. The rule is followed when the comment states the constraint as it holds now, with the date it was last checked when it describes something outside the code. Naming an option the code doesn't take, as in "reads the cached copy instead of calling the API, which allows 10 requests a minute", is fine when that option still exists, since the reader can check both. Why: the history belongs in the commit message, and in a comment it goes stale as soon as the code changes again. The date tells the reader how old the claim is without digging through the log.

Bad:
```python
# Used to retry forever, but that hung the nightly job after the server move, so now we stop at 3.
MAX_ATTEMPTS = 3
```

Good:
```python
# As of 2026-10-15 the server drops connections after 3 failed handshakes, so more attempts never succeed.
MAX_HANDSHAKE_ATTEMPTS = 3
```

### CR-A13: TODOs Need A Reason
A violation is a new TODO or FIXME with no ticket and no reason it cannot be done now. The rule is followed when every new TODO names a ticket or the blocker, or the work is done in the same change. A limit the code accepts on purpose gets a comment naming the limit and when to fix it, such as `# shortcut: loads the whole file into memory; stream it if reports pass 1 GB.` Why: a bare TODO never gets picked up, and later nobody can tell whether it still matters.

Bad:
```python
# TODO: support gzip
data = report_file.read_text()
```

Good:
```python
# TODO PROJ-123: support gzip once the exporter can write compressed reports.
data = report_file.read_text()
```

### CR-A14: Document Only Surprises
A violation is a README or doc sentence describing behavior every tool of its kind already has, such as a command-line tool printing to the terminal or stopping on Ctrl-C. The rule is followed when docs describe only what differs from that default, like a tool that detaches or writes to a file instead of the terminal. Why: readers skim past the obvious lines, and the one that matters gets skimmed with them.

Bad:
```markdown
Run `sync-reports` from a terminal. Output is printed to the terminal, and you can stop it with Ctrl-C.
```

Good:
```markdown
Run `sync-reports` from a terminal. It detaches after starting, so output goes to `~/.cache/sync-reports/sync.log`.
```

### CR-A15: Document Structure
A violation is a README or doc whose opening line does not say what kind of thing it describes, a section that relies on something explained later, or a heading in place of the usual word readers scan for. The rule is followed when the first line names the kind of thing, each section builds on the ones before it, and headings use the plain words like *Usage*, *Installation*, and *Configuration*. Why: readers decide from the first line whether a page is relevant, and then jump to the heading they expected.

Bad:
```markdown
# sync-reports

Uses the token from the setup step below.

## Running it

## Getting started
```

Good:
```markdown
# sync-reports

A command-line tool that copies finished reports to a shared directory.

## Installation

## Usage
```

### CR-A16: No Private References
A violation is a comment, help text, or message that points the reader to a file only the author can open, such as a personal notes file (`~/TODO.md`), a local scratch path, or a private doc. The rule is followed when the comment states the reason itself, or links something every reader of the repo can open (CR-A7). Code with no such references follows the rule. Why: other readers hit a dead end, and the note can move or vanish without the code changing.

Bad:
```bash
# See ~/TODO.md for why this sleeps.
sleep 5
```

Good:
```bash
# NFS dentry cache can hide a lock made on another host; 5s is the observed max staleness.
sleep 5
```

### CR-A17: Promises In Comments Are Tested
A violation is a comment that promises a guarantee, such as "always removes the work dir" or "sent once per message", with no test that fails when the guarantee breaks. The rule is followed when a test covers the case the comment promises, or the comment is reworded to say only what the code does. Why: the next reader takes the comment as fact, and an untested promise is often false in the very case it names.

Bad:
The comment promises the work dir is always removed, but when `build` fails the cleanup line never runs:
```python
# Always removes the work dir, so nothing is left behind.
build(work_dir)
shutil.rmtree(work_dir)
```

Good:
The code keeps the promise, and a test breaks if it stops:
```python
# Removes the work dir even when build() fails.
try:
    build(work_dir)
finally:
    shutil.rmtree(work_dir)
```
```python
def test_work_dir_removed_when_build_fails(tmp_path):
    with pytest.raises(BuildError):
        run_build(tmp_path / "work", fail=True)
    assert not (tmp_path / "work").exists()
```

## CR-B: Formatting and readability

### CR-B1: No Golfing
A violation is code written shorter at the cost of being harder to read, such as `and`/`or` chains used as an if-else, nested conditional expressions, or several assignments packed onto one line. The rule is followed when the plain version is used whenever it is easier to follow, even if it takes more lines. Why: code is read far more often than it is written, so every saved line costs each later reader.

Bad:
```python
label = error and f"failed: {error}" or skipped and "skipped" or "passed"
```

Good:
```python
if error:
    label = f"failed: {error}"
elif skipped:
    label = "skipped"
else:
    label = "passed"
```

### CR-B2: Break Expressions
A violation is one line that does several things at once: a comprehension that filters, transforms, and calls functions together, a call or command substitution nested inside another, or a chain of three or more calls. The rule is followed when intermediate results are assigned to named variables, one step per line.

Bad:
```python
results = [process(item, get_config(item)) for item in items if item.startswith("test_") and validate(item)]
```

Good:
```python
test_items = [item for item in items if item.startswith("test_")]
valid_items = [item for item in test_items if validate(item)]
results = [process(item, get_config(item)) for item in valid_items]
```

### CR-B3: Hoist Out Of Loops
A violation is a command or assignment inside a loop body whose result does not use the loop variable and so is the same on every pass, such as reading the same file or computing the same value each iteration. The rule is followed when such values are computed once above the loop. Code with no loops follows the rule. Why: inside the loop it hides the cost and reads as though it depends on the iteration.

Bad:
```python
for branch in branches:
    merge_base = shell.run(["git", "merge-base", "--octopus", *branches])
    print(merge_base, branch)
```

Good:
```python
merge_base = shell.run(["git", "merge-base", "--octopus", *branches])
for branch in branches:
    print(merge_base, branch)
```

### CR-B4: Clean Invocations
A violation is a short command, call, or list split one item per line when it would fit on a single line. The rule is followed when short invocations sit on one line and long ones are built per CR-B5.

Bad:
```python
cmd = [
    "git",
    "status",
    "--short",
]
```

Good:
```python
cmd = ["git", "status", "--short"]
```

### CR-B5: List Building
A violation is a command or argument list built by concatenating strings with `+`, `\` line continuations, or one long interpolated string. The rule is followed when the parts are collected in a list or array and appended one at a time. Code that builds no commands or argument lists follows the rule.

Bad:
```python
cmd = "rsync --archive " + \
      " ".join(f"--exclude={pattern}" for pattern in excludes) + \
      f" {source_dir} {dest_dir}"
```

Good:
```python
cmd = ["rsync", "--archive"]
cmd.extend(f"--exclude={pattern}" for pattern in excludes)
cmd.extend([source_dir, dest_dir])
```

### CR-B6: Step Parsing
A violation is a single regex or nested expression that pulls several fields out of text, a URL, or a path at once. The rule is followed when parsing happens in small sequential steps, such as split, then pick fields, then validate. Code with no text or path parsing follows the rule.

Bad:
```python
group_id, item_id = re.match(r".*?/groups/([^/]+)/.*?/items/([^/]+).*", full_url).groups()
```

Good:
```python
# https://gitlab.example.com/api/v4/groups/42/-/items/7
path_tokens = urlparse(full_url).path.strip("/").split("/")
segments = dict(zip(path_tokens, path_tokens[1:]))
if "groups" not in segments or "items" not in segments:
    sys.exit(f"ERROR: {full_url} is not a group item URL, expected /groups/<id>/-/items/<id>")

group_id = segments["groups"]
item_id = segments["items"]
```

### CR-B7: Vertical Spacing
A violation is two or more blank lines in a row anywhere other than directly before a section header banner (CR-B9). The rule is followed when one blank line separates functions and blocks. When a formatter such as black or ruff owns the file, its spacing wins.

Bad:
```python
def load_config():
    ...



def save_config():
    ...
```

Good:
```python
def load_config():
    ...

def save_config():
    ...
```

### CR-B8: Top Imports
A violation is an import, `require`, or `source` statement anywhere other than the top of the file, such as inside a function or halfway down. The rule is followed when every import is at the top. Code with no imports follows the rule. Why: a buried import hides a dependency.

Bad:
```python
def load_config(config_file):
    import yaml
    return yaml.safe_load(config_file.read_text())
```

Good:
```python
import yaml

def load_config(config_file):
    return yaml.safe_load(config_file.read_text())
```

### CR-B9: Section Headers
A violation is a section header banner whose title is not all caps, is longer than three words, or describes the code instead of naming the step; standard sections out of the order `IMPORTS`, `ARGUMENTS`, `ENVIRONMENT`, `HELPERS`; or step sections out of the order the code runs. The rule is followed when every banner is the language's comment marker plus 78 `=`, a short all-caps step name, and 78 `=` again. A small main section is called `MAIN`. Code with no section headers follows the rule, and Go uses doc comments instead of banners.

Bad:
```python
# ==============================================================================
# THIS SECTION PARSES THE BUILD LOG AND PULLS OUT THE ERRORS
# ==============================================================================
```

Good:
```python
# ==============================================================================
# BUILD LOG PARSING
# ==============================================================================
```

### CR-B10: Match The File
A violation is new code written in a different style from the rest of the same file, such as returning a dataclass where every other function returns a dict, or a naming or quoting style the file does not use. The rule is followed when new code matches the file's existing conventions. When the file conflicts with a rule here, the file wins for this change; fix the file in a separate change (CR-E3).

### CR-B11: Multi-line Text
A violation is fixed multi-line text, such as a help epilog, usage text, or a long message, built by joining a list of string literals with `'\n'.join([...])` or by `+` concatenation. The rule is followed when the text is one triple-quoted string. Joining lines computed at runtime follows the rule. A triple-quoted string reads exactly as it prints, with no quotes, commas, or separators in the way.

Bad:
```python
epilog = '\n'.join([
    'examples:',
    '  my-tool --input data.csv',
    '  my-tool --input data.csv --verbose',
])
```

Good:
```python
epilog = '''
examples:
  my-tool --input data.csv
  my-tool --input data.csv --verbose
'''
```

### CR-B12: Sets For Lookups
A violation is an `in` check against a list inside a loop, where the list is built once and only searched. The rule is followed when the list is turned into a set before the loop. Why: each check on a list scans every item, so the loop slows down with the square of the input size.

Bad:
```python
passed_names = [result.name for result in results if result.passed]
missing = [test for test in tests if test.name not in passed_names]
```

Good:
```python
passed_names = {result.name for result in results if result.passed}
missing = [test for test in tests if test.name not in passed_names]
```

## CR-C: Naming

### CR-C1: Specific Plain Names
A violation is a function or helper named with a generic verb such as `process`, `handle`, `do`, or `manage`, or with jargon such as `orchestrate`, `pipeline`, or `payload`. The rule is followed when every name says the concrete action or output, like `extract_build_errors`. Code with no named functions follows the rule.

Bad:
```python
def process_data(log_file):
    ...

def orchestrate_artifact_pipeline(payload):
    ...
```

Good:
```python
def extract_build_errors(log_file):
    ...

def upload_build_artifacts(files):
    ...
```

### CR-C2: Named Constants
A violation is a limit, threshold, or fixed key written as a bare literal inside the logic instead of an uppercase constant at the top of the file. The rule is followed when such values are named constants. Argument-parser defaults are exempt, since the parser is already the single place the value lives (CR-E4), and so are 0, 1, and plain exit codes.

Bad:
```python
if len(fields) > 20:
    fields = fields[:20]
```

Good:
```python
# The metadata API rejects requests with more than 20 fields.
MAX_METADATA_FIELDS = 20

if len(fields) > MAX_METADATA_FIELDS:
    fields = fields[:MAX_METADATA_FIELDS]
```

### CR-C3: Spell Names Out
A violation is a variable or function whose name is a single letter or a shortened word, such as `r`, `q`, `cfg`, `msg`, `out`, or `tmp`. The rule is followed when names are full words, like `config_file` or `build_id`. A plain index loop variable (`i`, `j`) is allowed, and a name that mirrors an API, JSON, or CSV field keeps the field's own spelling, like `jobid`.

Bad:
```python
out = run_build(cfg)
msg = out.splitlines()[-1]
for r in out.splitlines():
    ...
```

Good:
```python
output = run_build(config)
last_line = output.splitlines()[-1]
jobid = response["jobid"]
```

### CR-C4: File And Dir Suffixes
A variable holding a filesystem path is a violation when its name ends in `_path`, or says nothing about whether it is a file or a directory. The rule is followed when path names end in `_file`, `_dir`, or the extension, like `readme_md` or `config_json`. Code with no path variables follows the rule.

Bad:
```python
config_path = Path.home() / ".config" / "tool" / "config.yaml"
log_path = args.log_path
```

Good:
```python
config_yaml = Path.home() / ".config" / "tool" / "config.yaml"
log_dir = args.log_dir
```

### CR-C5: Count Prefix
A violation is an integer count named with a `_count` suffix or a phrase like `jobs_seen` instead of a `num_` prefix. The rule is followed when every count is named like `num_failures`. Code with no counters follows the rule. Why: a `_count` name reads as a collection until the reader finds the assignment.

Bad:
```python
failure_count = len(failed_jobs)
jobs_seen = 0
```

Good:
```python
num_failures = len(failed_jobs)
num_jobs = 0
```

### CR-C6: Name The Wrapper After The Tool
A violation is a pass-through wrapper around a tool named with decoration such as `run_`, `_cmd`, or `exec_`, like `run_tmux_cmd`. The rule is followed when the wrapper is named after the tool itself, like `tmux`. Code with no wrapper functions follows the rule.

Bad:
```python
def run_tmux_cmd(args):
    return shell.run(["tmux", *args])
```

Good:
```python
def tmux(args):
    return shell.run(["tmux", *args])
```

### CR-C7: One Meaning
A violation is a name, in code or in an example, built on a word with a second meaning the reader could pick instead, such as `order` (a purchase, or a sort order), `key` (a dict key, or a credential), or `run` (a verb, or a past execution). The rule is followed when every name has only one reasonable reading in its surrounding code or prose. Why: the reader takes the wrong meaning first and then has to work out that the code does not do it.

Bad:
`order` reads as sort order, but the function only adds prices:
```python
def order_total(prices):
    return sum(prices)
```

Good:
```python
def cart_total(prices):
    return sum(prices)
```

### CR-C8: Derived Values
A violation is a literal number, in code or a comment, that is computed from another named constant, such as `8192` where the value means two pages of `PAGE_SIZE`. The rule is followed when the value is written as the expression or refers to the constant by name. Why: the literal stays the same when the constant changes, and nothing flags the mismatch.

Bad:
```python
# Default memory page size on Linux.
PAGE_SIZE = 4096
BUFFER_SIZE = 8192  # two pages
```

Good:
```python
# Default memory page size on Linux.
PAGE_SIZE = 4096
BUFFER_SIZE = PAGE_SIZE * 2
```

## CR-D: Function design

### CR-D1: Inline Helpers
A violation is a helper function called from exactly one place whose body is short enough to read inline. The rule is followed when short single-use logic is written at its call site. Code with no helper functions follows the rule.

Bad:
```python
def is_prebuilt(source_file):
    return source_file.suffix in (".elf", ".axf")

for source_file in sources:
    if is_prebuilt(source_file):
        copy_source(source_file)
```

Good:
```python
for source_file in sources:
    if source_file.suffix in (".elf", ".axf"):
        copy_source(source_file)
```

### CR-D2: Direct Passthrough
A violation is a custom boolean option or parameter that only maps onto a flag the underlying tool already accepts, such as `skip_hooks=True` turning into `--no-verify`. The rule is followed when tool flags are passed straight through as arguments. The wrapper keeps the user's flags in their original order and puts any flags of its own before a `--` separator, since the tool reads everything after `--` as a file or argument, not a flag. Code that wraps no tool follows the rule.

Bad:
```python
def commit(message, skip_hooks=False):
    extra = ["--no-verify"] if skip_hooks else []
    run_git(["commit", "-m", message] + extra)
```

Good:
```python
def commit(message, git_args=()):
    run_git(["commit", "-m", message, *git_args])
```

### CR-D3: Existing Helpers
A violation is new code that re-implements a call the repository or the same file already wraps in a helper. The rule is followed when existing wrappers are used. The same applies to the standard library and well-known packages: use `shlex.quote`, `re.escape`, or `urllib.parse` rather than a hand-written version, which misses edge cases the library already handles. Why: a second copy drifts from the first and both have to be fixed later.

Bad:
```python
def current_branch():
    result = subprocess.run(["git", "branch", "--show-current"], capture_output=True, text=True, check=True)
    return result.stdout.strip()
```

Good:
```python
import shell

def current_branch():
    return shell.run(["git", "branch", "--show-current"])
```

### CR-D4: Cohesive Functions
A violation is a function that needs every caller to run a preparation step first, or a single-use setup step given its own public name. The rule is followed when the setup lives inside the function that owns the work, and the module exposes only the functions other files call. Code with no functions follows the rule.

Bad:
```python
def parse_build_errors(log_text):
    ...

log_text = build_log.read_text(errors="replace")
errors = parse_build_errors(log_text)
```

Good:
```python
def parse_build_errors(build_log):
    log_text = build_log.read_text(errors="replace")
    ...

errors = parse_build_errors(build_log)
```

### CR-D5: Return, Do Not Write
A violation is a function that takes a destination the caller already controls, such as an output file or stream, and writes its result there instead of returning it. The rule is followed when the function returns the result and the caller writes it. Code with no functions follows the rule.

Bad:
```python
def summarize_failures(results, log_file):
    lines = [f"{name}: {reason}" for name, reason in results]
    log_file.write_text("\n".join(lines))
```

Good:
```python
def summarize_failures(results):
    lines = [f"{name}: {reason}" for name, reason in results]
    return "\n".join(lines)

log_file.write_text(summarize_failures(results))
```

### CR-D6: No Nested Functions
A violation is a named function defined inside another function. The rule is followed when every function is defined at the top level of the file. Why: a nested function is invisible to tests and callers; hoist it if it is reused, or inline it per CR-D1 if not.

Bad:
```python
def build_report(rows):
    def format_row(row):
        return f"{row.name}: {row.status}"

    return "\n".join(format_row(row) for row in rows)
```

Good:
```python
def build_report(rows):
    return "\n".join(f"{row.name}: {row.status}" for row in rows)
```

### CR-D7: Parameterize Reuse
A violation is a file or block copied so a second caller can run the same code with a different hardcoded value. The rule is followed when the differing value is taken as a parameter. Do this once a second caller exists, not speculatively (CR-E5).

Bad:
The URL is baked in, so the next consumer has to copy the whole file:
```python
API_URL = "https://reports.example.com/api/v4"

def upload(report_file):
    requests.post(f"{API_URL}/reports", files={"report": report_file.read_bytes()})
```

Good:
```python
def upload(report_file, api_url):
    requests.post(f"{api_url}/reports", files={"report": report_file.read_bytes()})
```

### CR-D8: Plain Conditions
A violation is comparing a value against a literal boolean, such as `== True`, `is not False`, `== "true"`, or `[[ "$flag" == true ]]`. The rule is followed when the value is tested directly, or as an integer flag with `(( ))` in bash. Why: the comparison breaks the moment the value is `None` or an empty string.

Bad:
```python
if args.verbose is not False:
    print_details()
```

Good:
```python
if args.verbose:
    print_details()
```

### CR-D9: No Step Machinery
A violation is a step table, list of step functions, dispatcher, or registry that drives a fixed sequence that always runs the same way. The rule is followed when the steps run in order under section headers (CR-B9). Code with no such table follows the rule.

Bad:
```python
steps = [("fetch", fetch_sources), ("build", run_build), ("publish", upload_results)]
for name, step in steps:
    print(f"=== {name} ===")
    step()
```

Good:
```python
# ==============================================================================
# FETCH
# ==============================================================================
fetch_sources()


# ==============================================================================
# BUILD
# ==============================================================================
run_build()


# ==============================================================================
# PUBLISH
# ==============================================================================
upload_results()
```

### CR-D10: One Lookup
A violation is the same lookup or parsing step written out in two or more places, especially when the copies handle a missing input differently: one warns, one exits, one raises a traceback, one never checks. The rule is followed when the step lives in one helper that reports what is missing, and each caller decides whether that is fatal. Code that performs the step once follows the rule. Why: copies drift apart, so the same missing file gives a clear error in one command and a traceback in another.

Bad:
```python
def build(root=None):
    root = root or find_root()
    tool = root / 'bin' / 'my-tool'
    if not tool.exists():
        sys.exit(f"ERROR: {tool} not found")

def query(root=None):
    tool = (root or find_root()) / 'bin' / 'my-tool'
```

Good:
```python
def find_tool(root=None):
    root = Path(root) if root else find_root()
    tool = root / 'bin' / 'my-tool'
    if not tool.exists():
        raise FileNotFoundError(f"{tool} not found")
    return root, tool
```

### CR-D11: Explicit Dependencies
A violation is a function that only works if another function ran first, with nothing in the code enforcing it, such as reading a global that a setup function fills in. The rule is followed when the function takes what it needs as a parameter, or checks for it and fails with a message naming the setup step. Why: the hidden dependency breaks silently the first time someone calls the function from a new place.

Bad:
`get_output_dir()` fails with a `NameError` unless `load_settings()` ran first:
```python
def load_settings(config_file):
    global SETTINGS
    SETTINGS = read_settings(config_file)

def get_output_dir():
    return SETTINGS["output_dir"]
```

Good:
```python
def get_output_dir(settings):
    return settings["output_dir"]
```

## CR-E: Change hygiene

### CR-E1: Delete Dead Code
A violation is an unused import, variable, or function, a commented-out block of code, a condition that guards nothing, or leftover debug scaffolding. The rule is followed when everything in the code is used. A condition is dead when removing it changes no result, because nothing reads what it guards: delete it instead of writing a test for it. Within a diff, this applies only to code the change touches (CR-E3).

### CR-E2: Reachable Features
A violation is a new branch for a value that the argument parser or enumeration does not allow, so the branch can never run, or a new function, type, or option that only tests call, in a change whose description, docs, or comments say the feature works, such as "revoked sessions are dropped" or "the key set refreshes hourly". The rule is followed when the allowed values are updated in the same change as the new branch, and a non-test caller in the same change runs each new entry point, or the description and the doc say it is library-only and name the change that will wire it in. Changes that add no branches or entry points follow the rule. Why: the tests pass and the diff reads well, so readers take the feature as live while nothing in the shipped program ever runs it.

Bad:
`--format yaml` exits with "invalid choice", so the new branch is dead code:
```python
parser.add_argument("--format", choices=["json", "csv"], default="json")

if args.format == "yaml":
    return yaml.safe_dump(report)
```

Good:
```python
parser.add_argument("--format", choices=["json", "csv", "yaml"], default="json")

if args.format == "yaml":
    return yaml.safe_dump(report)
```

### CR-E3: Stay In Scope
A violation is a change that includes unrelated edits, such as reformatting, renaming, or moving code it is not fixing. The rule is followed when every edit serves the change. This rule needs a diff; a whole file reviewed without history follows it.

### CR-E4: One Source
A violation is the same value defined in two places, such as a default set in both the argument parser and the function it feeds, or a constant declared in two files. The rule is followed when each value is defined once. When one rule has to exist in two places that can't share code, such as a filter written in both Python and SQL, each copy names the other in a comment and a test checks that both give the same answer, such as one fixture file that both test suites read. For a CLI, the parser holds the default and the function takes the value as a required parameter.

Bad:
The same default lives in two places:
```python
parser.add_argument("--timeout", type=int, default=30)

def fetch_report(timeout=30):
    ...
```

Good:
```python
# 30s is roughly double the slowest response measured against this endpoint (~14s).
parser.add_argument("--timeout", type=int, default=30)

def fetch_report(timeout):
    ...

fetch_report(args.timeout)
```

### CR-E5: No Speculation
A violation is an option, parameter, hook, or setting that no caller uses. The rule is followed when every option is used by a real caller. Why: the guess about future needs is usually wrong by the time a caller shows up.

Bad:
No caller passes `dry_run`, `retries`, or `mirror_url`:
```python
def upload_report(report_file, dry_run=False, retries=0, mirror_url=None):
    ...
```

Good:
```python
def upload_report(report_file):
    ...
```

### CR-E6: Changes Update Every Reference
A violation is a change that renames or moves a file, function, flag, setting, or stored state, or rewords text a user or another program sees, and leaves a reference to the old version behind, such as a default argument, a README, a help string, a test fixture, a golden or expected-output file in another package, a `file:line` citation of code that moved, or a reader that still computes a stored key from the old name. The rule is followed when a search of the whole repo for the old name, text, or cited range finds nothing the change should have updated, or only references that must keep the old version, each listed with its reason in the commit message. A reviewer who suggests new wording runs the same search and names the hits. For moved stored state, every reader maps its key through the same function the move used, and a test moves the state and then runs each reader. A repo that cites line numbers in more than a few places is better served by a CI check that each cited line still holds a named anchor. Changes that rename, move, and reword nothing follow the rule. Why: a stale reference fails far from the change, in a default nobody passes, a test in another package that breaks only in CI, a citation that sends the reader to unrelated code, or a reader that finds an empty store instead of an error.

Bad:
The script was renamed, but the default still points at the old name:
```python
# scripts/check-upload.py was renamed to scripts/verify-upload.py
parser.add_argument("--checker", default="scripts/check-upload.py")
```

Good:
```python
parser.add_argument("--checker", default="scripts/verify-upload.py")
```

### CR-E7: Opt In To Changed Defaults
A violation is a change to the default behavior of a function, endpoint, or flag that other callers use, with no opt-in parameter and not every caller checked. The rule is followed when the default stays the same and the new behavior sits behind a parameter, or when the commit message lists every caller and why the new default is right for each. Changes that leave every shared default alone follow the rule. Why: callers that never asked for the new behavior get it without anyone noticing.

Bad:
`get_orders` used to sort by id, and every other caller now gets the new order:
```python
def get_orders(customer_id):
    orders = load_orders(customer_id)
    return sorted(orders, key=lambda order: order.last_activity, reverse=True)
```

Good:
```python
def get_orders(customer_id, by_activity=False):
    orders = load_orders(customer_id)
    if by_activity:
        return sorted(orders, key=lambda order: order.last_activity, reverse=True)
    return sorted(orders, key=lambda order: order.id)
```

### CR-E8: Changes Keep Saved State Loadable
A violation is a change that deletes a step, check, or job type while saved data outside the repo, such as queued jobs or users' config files, still names it, or that adds a required field to a record read back from disk or a queue, such as a JSON object or a serialized struct, with no default. The rule is followed when the same change migrates that data, or keeps a stub under the old name that does nothing and says it was retired, or gives the new field a default, and a test loads data saved before the change. Why: every saved item that names the step, or lacks the field, fails when it is loaded, often with an error that does not mention the change, long after the change merged.

Bad:
The `thumbnail` step is deleted, but queued jobs still say `thumbnail`, so each one fails with `KeyError: 'thumbnail'`:
```python
HANDLERS = {"resize": resize_image, "watermark": add_watermark}
handler = HANDLERS[job.kind]
```

Good:
```python
def skip_retired_step(job):
    log.info("job %s: the thumbnail step was removed, nothing to do", job.id)

HANDLERS = {"resize": resize_image, "watermark": add_watermark, "thumbnail": skip_retired_step}
handler = HANDLERS[job.kind]
```

### CR-E9: Design Notes Change With The Code
A violation is a change that makes the code behave differently from a README or design note that describes it, such as a different id format or a check moved to another place, while the note stays as it was. The rule is followed when the same change updates the note, or cuts the note down to point at the code. CR-E6 covers renames and reworded text, and this covers behavior. Why: readers trust the note over the code, so the next reviewer reports the drift as a bug or builds on the wrong behavior.

Bad:
The README says the cache key is the URL. The change adds the user id to the key, and the README is left as it was:
```python
# README.md: "The cache key is the URL."
key = f"{user_id}:{url}"
```

Good:
The same change updates the README sentence to: "The cache key is the user id and the URL."

### CR-E10: Derive, Do Not Mark
A violation is writing state onto other records when it can be worked out from data already kept, such as marking older orders "replaced" when a newer one arrives. The rule is followed when that state is computed from the source when it is read. Why: marks written into several records race with concurrent writers and drift away from the source, so a record can show the wrong state.

Bad:
Each new order edits every older order. Two runs at once can leave an old order marked wrong:
```python
for older in pending_orders(customer):
    older["replaced_by"] = new_order.id
    save_order(older)
```

Good:
```python
def is_replaced(order, all_orders):
    return any(other.id > order.id and other.customer == order.customer for other in all_orders)
```

### CR-E11: Old-Version Fallbacks Only For Separately Deployed Parts
A violation is code that tolerates an older version of another part that always ships and restarts with it, or a fallback for an older part with no comment saying which part and why it can lag. The rule is followed when a fallback exists only for a part deployed on its own schedule, and its comment names that part. Why: a fallback for a part that can't lag is dead code that hides a real error as "old version".

Bad:
The client and the server are in one repo and deploy together, so a 404 here is a bug, not an old server. The fallback hides it:
```python
response = api.get("/api/tags")
if response.status == 404:
    return []
```

Good:
```python
# The sync agent runs on other hosts and can lag behind the server, so an older server has no /api/tags.
response = api.get("/api/tags")
if response.status == 404:
    return []
```

### CR-E12: Claim Wire Numbers Before Using Them
A violation is a branch that adds a field to a shared message format, such as a protobuf message, by taking the next free number, while other branches can take the same number. The rule is followed when the number is first claimed in one shared place, such as a registry file, and a number that has shipped is never reused or renumbered. Why: two branches pick the same number, the second to merge must renumber, and any build made in between reads one field as the other.

Bad:
Two branches each take 73, the next free number on their own branch, for different fields:
```proto
// branch add-title
SetTitle set_title = 73;

// branch add-pause
Pause pause = 73;
```

Good:
Each branch first adds its number to a registry file that everyone merges from, so the second branch sees 73 is taken and uses 74:
```text
# WIRE_NUMBERS.md
73  ClientCommand.set_title
74  ClientCommand.pause
```

### CR-E13: An Unset Setting Leaves Existing State Alone
A violation is a setting whose unset value is written over state that already exists, such as a default replica count, retention, or size limit applied to existing tables, streams, or buckets each time the program starts. The rule is followed when an unset setting applies only to things the program creates, changing existing state needs the setting given explicitly or a separate migration command, and a mode that only reads, such as verify or report, opens the store read-only. Why: one process started without the variable, such as a debug run or a maintenance tool, quietly downgrades live data, and nothing reports an error.

Bad:
With `STREAM_COPIES` unset, `num_copies` is 1, and every start shrinks existing 3-copy streams to one copy:
```python
def open_store(client, num_copies):
    for name in STREAM_NAMES:
        if client.has_stream(name):
            client.update_stream(name, num_replicas=num_copies)
        else:
            client.create_stream(name, num_replicas=num_copies)
```

Good:
The setting applies only to new streams. Changing existing ones is a separate command that needs the count given:
```python
def open_store(client, num_copies):
    for name in STREAM_NAMES:
        if not client.has_stream(name):
            client.create_stream(name, num_replicas=num_copies)
```

### CR-E14: A Gate Reads Its Settings From The Base
A violation is a check that reads its own settings, such as a tool version pin, a lint rule set, a test path list, or an allow list, from the working tree of the change it is judging, including config files the change adds in subdirectories. The rule is followed when the check reads those settings from the merge base or from a location the change can't write, and a change that adds or edits any file the tool reads as config, in any directory, fails the check or needs a person. Why: a change that may edit the rules can pass any rule, and a nested config file is easy to miss in review because it looks like ordinary project setup.

Bad:
A change that empties `select` in `ruff.toml`, or adds `pkg/ruff.toml` with `ignore = ["F"]`, passes the lint it just switched off:
```python
def lint_settings():
    return Path("ruff.toml").read_text()
```

Good:
```python
RUFF_CONFIG_NAMES = {"pyproject.toml", "ruff.toml", ".ruff.toml"}

def lint_settings(merge_base, changed_files):
    changed_configs = [name for name in changed_files if Path(name).name in RUFF_CONFIG_NAMES]
    if changed_configs:
        sys.exit(f"ERROR: lint gate: the change edits lint config {changed_configs}; ask a maintainer to review it")
    return git("show", f"{merge_base}:ruff.toml")
```

### CR-E15: CI Jobs That Need Outside Settings Fail Alone
A violation is a change that adds a CI job or gate that depends on something the diff can't ship, such as a project variable, a deploy token, another project's permission, or an outside mirror, when no pipeline on the change's head has run that job and passed, or when the job sits where its failure keeps the build and test jobs from running, such as an earlier stage or a job every later stage waits on. The rule is followed when the prerequisite is set, one pipeline on the head shows the job passing, every tool the job runs is set not to prompt, such as `GIT_TERMINAL_PROMPT=0` for git, so a missing credential fails at once with the variable or permission it needs, and the job runs alongside the build and tests, for example in the same stage or with `needs: []` on the build jobs. Changes that add no such job follow the rule. Why: merged first, or once the setting expires, the job turns every pipeline red and the jobs behind it never run, so every open change loses its build and test results and reviewers can't tell a broken change from a broken setting.

Bad:
With `MIRROR_TOKEN` unset, git waits for a password on the runner until the job times out, and the build and test stages never start:
```yaml
stages: [check, build, test]

dependency-mirror:
  stage: check
  script:
    - git clone https://mirror.example.org/deps.git
```

Good:
```yaml
stages: [build, test]

dependency-mirror:
  stage: build
  needs: []
  variables:
    GIT_TERMINAL_PROMPT: "0"
  script:
    - 'test -n "$MIRROR_TOKEN" || { echo "ERROR: dependency-mirror needs the MIRROR_TOKEN CI/CD variable; ask a maintainer to set it" >&2; exit 1; }'
    - git clone https://mirror.example.org/deps.git
```

### CR-E16: Stack On A Change, Don't Copy Its Files
A violation is a commit that copies files from another open change, or cherry-picks its commits, instead of basing the branch on that change. The rule is followed when the branch is stacked on the change that owns the files. Where a copy can't be avoided, the commit message and the description name the owning change and the commit copied, say which of the two must land second and take the other's latest version, and a check fails when the copy and the owner's current head differ. Changes that copy nothing from an open change follow the rule. Why: the source keeps changing after the copy, so whichever change lands second reverts every fix made in between, often in security code where nothing else notices.

Bad:
The copy shows up as this branch's own commit, and it misses every fix `auth-mr` makes afterward:
```bash
git checkout -b add-verifier main
git checkout auth-mr -- crates/peercred/
git commit -m "Add peercred crate for the verifier"
```

Good:
The branch carries only its own work, and a rebase picks up each fix to `auth-mr`:
```bash
git checkout -b add-verifier auth-mr
```

### CR-E17: Regenerate Machine-Built Files, Don't Hand-Resolve Them
A violation is a merge conflict in a generated file, such as compiled HTML, a generated index, or a build tool's output, that was resolved by editing between the conflict markers. The rule is followed when the conflict is resolved in the source files and the generator is run again on the merged sources. Merges with no conflict in a generated file follow the rule. Why: a hand-merged file matches no set of sources, so the next generator run silently replaces it.

Bad:
```bash
git merge main
vim site/index.html   # pick lines from each side of the markers
git add site/index.html
```

Good:
```bash
git merge main
git checkout --theirs site/index.html
scripts/build_site.sh
git add site/index.html
```

### CR-E18: A Fix Covers Every Place With The Same Pattern
A violation is a fix applied at one call site, writer, or layer while other code with the same pattern is left as it was. The rule is followed when the change lists every caller, writer, and reader of that pattern and says whether the fix covers each. Why: the bug report names one path, so the same bug survives on the others.

Bad:
The limit guards the save, but the rewrite builds the same one-batch write and still overflows:
```python
def write_save(session):
    store.write_batch(chunked(session.transcript, MAX_BATCH))

def rewrite_with_calls(session):
    store.write_batch(session.transcript)
```

Good:
Both writers go through one function, and the description names both:
```python
def write_transcript(transcript):
    store.write_batch(chunked(transcript, MAX_BATCH))
```

### CR-E19: Check Every Reader And Clearer Of A Flag A Fix Touches
A violation is a fix that adds, keeps, or clears a flag, such as a pending bit, without checking every place that reads, writes, or clears it. The rule is followed when no path leaves the flag set with nothing to clear it, or clears it while its work is still pending. Why: work is dropped when one path clears the flag early, and a flag nothing clears blocks for good.

Bad:
The replace clears the pending mark when no items are queued, but a queued sync is stored as an attach row, so its mark is lost:
```python
def replace(session, items):
    store.save(session, items)
    if not store.items_waiting(session):
        store.clear_pending(session)
```

Good:
```python
def replace(session, items):
    store.save(session, items)
    if not store.anything_waiting(session):   # items and attach rows
        store.clear_pending(session)
```

### CR-E20: Every Name The Code Reads Has A Writer
A violation is code that reads an environment variable, setting, header, or file another part of the system writes, with no writer of that exact name. The rule is followed when the writer is named (`file:line`) or a test sets the value the way the real producer does. Why: a misspelled name gives no error, so the check is silently dead.

Bad:
The deploy script exports `ORBI_SAFE_MODE`, so this check never fires:
```python
if os.environ.get("ORBI_SAFEMODE") == "1":
    refuse_writes()
```

Good:
```python
# Set by deploy/run.sh:42.
if os.environ.get("ORBI_SAFE_MODE") == "1":
    refuse_writes()
```

### CR-E21: A Gate Counts A Check That Didn't Run As Failed
A violation is a merge gate that passes when a check it requires was skipped, was cancelled, or has no result, or that reads results from a commit other than the head. The rule is followed when the gate names each required check, passes only when every one of them reports success on the head commit, and names the checks that didn't. Changes that add or edit no gate follow the rule. Why: a gate that only looks for failures treats a check that never ran as green. In one project, two changes merged from heads whose test jobs had been cancelled.

Bad:
`{"test": "cancelled", "lint": "success"}` passes, and so does `{"lint": "success"}`, where the test job never started:
```python
def gate_passes(checks: dict[str, str]) -> bool:
    return not any(result == "failure" for result in checks.values())
```

Good:
```python
REQUIRED_CHECKS = ("test", "lint")


def checks_not_passed(checks: dict[str, str]) -> list[str]:
    return [name for name in REQUIRED_CHECKS if checks.get(name) != "success"]
```

## CR-F: Errors and failure handling

### CR-F1: Guard Clauses
A violation is an `if` nested inside another `if` to protect the main work, where the failure case could be checked first with an early `continue`, `next`, `return`, or `exit`. The rule is followed when failure checks come first and exit early, leaving the main path unindented.

Bad:
```python
for log_file in log_files:
    if log_file.exists():
        if log_file.stat().st_size > 0:
            error = parse_log_error(log_file)
            if error:
                return error
            process_log_file(log_file)
```

Good:
```python
for log_file in log_files:
    if not log_file.exists():
        continue
    if log_file.stat().st_size == 0:
        continue
    error = parse_log_error(log_file)
    if error:
        return error
    process_log_file(log_file)
```

### CR-F2: Handle Then Pass Through
A violation is a negated test on an exit or return value that exits early, followed by handling and a second exit repeating the same value, such as `if exit_code != TIMEOUT: exit(exit_code)` then handling then `exit(TIMEOUT)`. The rule is followed when the code tests the case it handles with `==` and falls through to one exit. Code that never passes through an exit code follows the rule.

Bad:
```python
if exit_code != TIMEOUT_EXIT_CODE:
    sys.exit(exit_code)
print_timeout_help()
sys.exit(TIMEOUT_EXIT_CODE)
```

Good:
```python
if exit_code == TIMEOUT_EXIT_CODE:
    print_timeout_help()
sys.exit(exit_code)
```

### CR-F3: Bounded Retries
A violation is a retry loop with no attempt limit, a retry that sleeps the same amount every time instead of backing off exponentially, or retries that do not print the failure reason to stderr. The rule is followed when retries are bounded, back off, and log each failed attempt. An automatic retry runs only when the failed attempt changed nothing. A request that timed out may still have reached the server, so a post or send is not retried unless the server can tell a repeat from a new request. Code with no retries follows the rule.

Bad:
```python
while True:
    try:
        run_build()
        break
    except TransientError:
        time.sleep(2)
```

Good:
```python
# 3 attempts covers the transient fetch failures seen in CI; beyond that it is a real break.
MAX_ATTEMPTS = 3
# 2s doubling per attempt is a guess, nothing measured.
BACKOFF_BASE_SECONDS = 2

for attempt in range(1, MAX_ATTEMPTS + 1):
    try:
        run_build()
        break
    except TransientError as error:
        print(f"Attempt {attempt} of {MAX_ATTEMPTS} failed: {error}", file=sys.stderr)
        if attempt == MAX_ATTEMPTS:
            raise
        time.sleep(BACKOFF_BASE_SECONDS * 2 ** (attempt - 1))
```

### CR-F4: Loud Failures
A violation is a missing prerequisite, such as a config file or an environment variable the code needs, or a conflicting flag handled with a warning and then continuing, or an error message that names the failure without saying how to fix it. The rule is followed when such problems are checked upfront and exit with one line that ends with the remedy: what to create, which flag to pass, or which value to change.

Bad:
```python
if not config_file.exists():
    print("WARNING: config file not found, continuing without a config")
```

Good:
```python
if not config_file.exists():
    sys.exit(f"ERROR: config file {config_file} not found, create it or pass --config")
```

### CR-F5: Debug Context
A violation is an error message that does not say what kind of failure happened or leaves out the identifiers needed to debug it, such as which run, host, path, or value, like a bare `run failed`. The rule is followed when every error names the failure and the identifiers. A run that started and never finished is reported as interrupted, not as a bad result.

Bad:
```python
if "No space left on device" in log_text:
    sys.exit("ERROR: job failed, disk full")

if not result_file.exists():
    sys.exit("ERROR: run failed")
```

Good:
The job runs on a remote node, so the host and mount are the only way to tell which disk filled:
```python
if "No space left on device" in log_text:
    sys.exit(f"ERROR: no space left on {hostname}:{mount_dir}, clean up that mount or rerun on another host")

if not result_file.exists():
    sys.exit(f"ERROR: {run_name} started but never wrote {result_file} (it may have died before finishing)")
```

### CR-F6: Boundary Validation
A violation is the same check on external input repeated in several functions instead of once where the input enters the program. The rule is followed when each input is validated once at its entry point. A value handed to another program enters that program too, so the receiver checks it again at its own entry point instead of trusting the sender. A request or config with an unknown field is refused, not ignored, so a misspelled field name fails instead of quietly falling back to the default.

Bad:
Every caller re-checks what the loader should have guaranteed:
```python
def run_step(config):
    if "timeout" not in config:
        sys.exit("ERROR: missing timeout")
    ...
```

Good:
```python
def load_config(config_file):
    config = yaml.safe_load(config_file.read_text()) or {}
    if "timeout" not in config:
        sys.exit(f"ERROR: {config_file} is missing required field 'timeout'")
    return config

def run_step(config):
    ...
```

### CR-F7: Check Before Try
A violation is a `try`, `rescue`, or `except` used for a condition that could be tested upfront, such as catching file-not-found instead of checking that the file exists. The rule is followed when exceptions are caught only where a check is impractical, such as parsing or a network call. Code with no exception handling follows the rule.

Bad:
A missing file can be tested for, so an `except` is the wrong tool:
```python
try:
    config = yaml.safe_load(config_file.read_text())
except FileNotFoundError:
    sys.exit(f"ERROR: {config_file} not found")
```

Good:
```python
if not config_file.exists():
    sys.exit(f"ERROR: {config_file} not found, create it or pass --config")

config = yaml.safe_load(config_file.read_text())
```

### CR-F8: Narrow Excepts
A violation is a bare or broad catch that swallows an error and continues, such as `except:`, `except Exception`, a `rescue` with no error class, `|| true` on a command whose success matters, or a lookup that reports every error as "not found". The rule is followed when only the specific expected error is caught and the code then exits or re-raises. Code with no error catching follows the rule.

Bad:
```python
try:
    config = yaml.safe_load(config_file.read_text())
except Exception:
    config = {}
```

Good:
Malformed YAML can only be detected by parsing, so here the `except` is the check:
```python
try:
    config = yaml.safe_load(config_file.read_text())
except yaml.YAMLError as error:
    sys.exit(f"ERROR: {config_file} is not valid YAML: {error}")
```

### CR-F9: Always Timeout
A violation is a network call, such as `curl`, `wget`, `ssh`, `requests.get`, or `Net::HTTP`, with no timeout option like `--max-time`, `--connect-timeout`, `timeout=`, or `read_timeout:`. The rule is followed when every network call sets an explicit timeout. Code with no network calls follows the rule. Why: most clients wait forever, so one unresponsive server hangs the job.

Bad:
```python
response = requests.get(url)
```

Good:
```python
# 30s is roughly double the slowest response measured against this endpoint (~14s).
REQUEST_TIMEOUT_SECONDS = 30

response = requests.get(url, timeout=REQUEST_TIMEOUT_SECONDS)
```

### CR-F10: Check In The Write
A violation is a write that depends on a check made earlier in a separate step, such as reading a row and then updating it by id alone, or checking a rate limit and recording the attempt only after slow work. The rule is followed when the write repeats the check in its own condition, or the check and the write run inside one transaction or lock, and the code reports when the condition no longer holds; code with no such check-then-write follows the rule. Why: anything that changes in between is silently undone, and the bug only shows up under concurrent use, which normal tests never create.

Bad:
```python
ticket = db.get_ticket(ticket_id)
if ticket.status != "open":
    raise Conflict("ticket is closed")
query = "UPDATE tickets SET status = 'assigned', assignee = ? WHERE id = ?"
db.execute(query, user_id, ticket_id)
```

Good:
```python
query = "UPDATE tickets SET status = 'assigned', assignee = ? WHERE id = ? AND status = 'open'"
updated = db.execute(query, user_id, ticket_id)
if updated.rowcount == 0:
    raise Conflict("ticket changed while this request ran; reload and try again")
```

### CR-F11: Say The Side Effect Happened
A violation is a step after an irreversible action, such as posting, sending, or deploying, whose failure makes the program report that the whole operation failed, or a timeout or dropped connection on the action itself that the program treats as "not done". The rule is followed when any failure after the action says the action already happened and how to finish by hand, or when nothing that can fail runs after it. Before redoing an action whose last attempt got no answer, the code checks whether it happened, such as listing recent posts for an identical body, and records it if so; the call has a timeout (CR-F9), and its error says the action may have happened and how to check. Code with no irreversible action follows the rule. Why: a caller told "failed" retries, and the retry repeats the action; a lost reply is the one case where the server may have acted and the client can't tell.

Bad:
A full disk raises after the post, so the caller sees an error and posts again:
```python
message_id = post_message(room_id, body)
save_sent_record(sent_file, message_id)
```

Good:
A full disk can only be detected by writing, so here the `except` is the check:
```python
message_id = post_message(room_id, body)
try:
    save_sent_record(sent_file, message_id)
except OSError as error:
    sys.exit(f"ERROR: posted message {message_id} but could not record it in {sent_file} ({error}); do not post again, add the id by hand")
```

### CR-F12: Kill The Process Group On Timeout
A violation is a timeout on a child process that can start children of its own, such as a shell script or a build tool, where the timeout kills only the direct child. The rule is followed when the child runs in its own process group and the timeout kills the whole group. The code keeps the child's pid until it has been waited for, so a cleanup that runs during a slow stop, such as on Ctrl-C, still finds and kills it. Once the child exits, normally or not, the code also kills what is left in its group, since a background process it started keeps running and can hold the child's output open. Code with no subprocess timeouts, or whose children start no processes, follows the rule. Why: the grandchildren keep running after the timeout and pile up with every run.

Bad:
`subprocess.run` kills only `check-tool`, and the processes it started keep running:
```python
subprocess.run(["./check-tool"], timeout=CHECK_TIMEOUT_SECONDS)
```

Good:
```python
process = subprocess.Popen(["./check-tool"], start_new_session=True)
try:
    process.wait(timeout=CHECK_TIMEOUT_SECONDS)
except subprocess.TimeoutExpired:
    os.killpg(process.pid, signal.SIGKILL)
    process.wait()
    sys.exit(f"ERROR: ./check-tool did not finish in {CHECK_TIMEOUT_SECONDS}s; run it by hand to see where it hangs")
```

### CR-F13: Check A Pid Before Signalling It
A violation is code that signals a pid read from a file without first confirming that the pid is still the same process that wrote it. The rule is followed when the pid file also records the process start time and the signaller compares it before signalling, or when the code only signals children it started and still holds a handle to. Code that sends no signals follows the rule. Why: pids are reused, so a stale pid file can signal an unrelated process, and a check on the command line alone still matches a second copy of the same program.

Bad:
```python
launcher_pid = int(pid_file.read_text())
os.kill(launcher_pid, signal.SIGUSR2)
```

Good:
A pid and its start time together name exactly one process:
```python
def get_start_time(pid):
    # The process can exit between any separate check and the read, so the read is the check.
    try:
        stat_text = Path(f"/proc/{pid}/stat").read_text()
    except FileNotFoundError:
        return None
    # The command name can hold spaces and parens; start time is field 22 of proc(5), the 20th after the name.
    return stat_text.rsplit(")", 1)[1].split()[19]

# In the launcher:
pid_file.write_text(f"{os.getpid()} {get_start_time(os.getpid())}\n")

# In the signaller:
launcher_pid, start_time = pid_file.read_text().split()
if get_start_time(launcher_pid) != start_time:
    sys.exit(f"ERROR: pid {launcher_pid} in {pid_file} is no longer the launcher; start the workflow again")
# A pid reused in the microseconds between this check and the kill still gets the signal; pidfd closes that gap.
os.kill(int(launcher_pid), signal.SIGUSR2)
```

### CR-F14: Record, Then Publish
A violation is notifying a worker or another process to run a job before saving the record that defines it. The rule is followed when the database or log entry commits first and the notification or enqueue happens second. Code that hands no work to another process follows the rule. Why: if notifying happens first and the save fails or crashes, a background worker picks up a job that has no record, no parameters, and no audit trail.

Bad:
The worker can wake and look up the job before its record exists:
```python
notify_worker(job_id)
db.save_job(job_id, payload)
```

Good:
```python
db.save_job(job_id, payload)
notify_worker(job_id)
```

### CR-F15: One Bad Item Does Not Fail The List
A violation is a loop over many independent items, such as files, hosts, or records, that stops the whole run when one item fails to read or parse. The rule is followed when a bad item is skipped or shown as broken with its name and reason, and the run fails as a whole only when the source itself fails, such as the directory being unreadable. Code that processes no list of independent items follows the rule. Why: one corrupt file hides every good result, and the person reading the output can't tell which item broke.

Bad:
One truncated JSON file makes the whole report exit with a traceback:
```python
for result_json in sorted(results_dir.glob("*.json")):
    results.append(json.loads(result_json.read_text()))
```

Good:
```python
for result_json in sorted(results_dir.glob("*.json")):
    try:
        results.append(json.loads(result_json.read_text()))
    except json.JSONDecodeError as error:
        print(f"WARNING: skipping {result_json}, not valid JSON: {error}", file=sys.stderr)
```

### CR-F16: Bound State Carried Between Runs
A violation is a file or table that a program reads at the start of each run and adds to at the end, such as a list of processed ids or a cache of past answers, with no limit on how old or how large it can get. The rule is followed when old entries are dropped by age or count, the limit has a comment saying where it came from, and the docs say how to reset the state by hand. Programs that keep nothing between runs follow the rule. Why: the file grows until every run slows down or runs out of space, and a bad entry stays forever because nothing ever removes it.

Bad:
Every id ever processed stays in the file, so after a year each run loads and saves millions of lines:
```python
seen_ids = set(seen_file.read_text().split())
...
seen_file.write_text("\n".join(seen_ids | new_ids))
```

Good:
```python
# Reports older than 30 days are archived upstream and never come back, so older ids can go.
SEEN_MAX_AGE_SECONDS = 30 * 24 * 3600

seen = json.loads(seen_file.read_text())
cutoff = time.time() - SEEN_MAX_AGE_SECONDS
seen = {report_id: seen_at for report_id, seen_at in seen.items() if seen_at > cutoff}
```

### CR-F17: Advance After Success
A violation is recording that work is done before the work has succeeded. That includes saving a "done up to here" marker, such as the id of the last message handled, and removing an item from a saved queue. It also includes a record of finished steps that names each step by its position in the input, such as `line:3`. The rule is followed when the marker is saved, or the item removed, only after every step it stands for has succeeded, so a failed step is tried again later, and each step is named by something that moves with it, such as a hash of its payload or a file name. Why: once the message is marked done or the item is gone, nothing goes back for the work that failed. The input is most often edited right after a partial failure, and that shifts every position, so a finished step runs again or an unfinished one is skipped.

Bad:
If `send_email` fails, the message is already marked as sent and is never retried:
```python
mark_as_sent(message.id)
send_email(message)
```

Good:
```python
send_email(message)
mark_as_sent(message.id)
```

### CR-F18: One Record Per Request
A violation is keeping pending work under a key coarser than what a reply names, such as one slot per user when each reply answers one request. The rule is followed when each request has its own record and a reply finds the record it names. Why: a second request silently overwrites the first, and the first can never be answered.

Bad:
A user who files three expense reports leaves only the last one waiting for approval. The first two are overwritten:
```python
pending_approvals[user_id] = report
```

Good:
```python
pending_approvals[report.id] = report
```

### CR-F19: Retry Keys Name One Attempt
A violation is a retry key, such as an id the server uses to drop duplicate requests, built from the content plus a scope that outlives one attempt, such as a whole account. The rule is followed when the key's scope is one attempt, so a real retry matches and a second, intended identical action does not. Why: a long-lived scope turns a second identical action into a retry, and it is dropped without a word.

Bad:
Two separate $5 transfers from the same account get the same key, so the server drops the second as a retry:
```python
key = sha256(f"{account_id}:{amount}")
create_transfer(account_id, amount, key)
```

Good:
`attempt_id` is made once per transfer and reused only when that same transfer is retried:
```python
key = sha256(f"{attempt_id}:{account_id}:{amount}")
create_transfer(account_id, amount, key)
```

### CR-F20: Timers Start In This Run
A violation is a timeout that measures saved jobs from a start time written by an earlier run, before this run has started them. The rule is followed when saved jobs are left out of the timer until this run starts them. Why: the saved time includes every minute the program was off, so the timeout fires on the first check after a restart, for work this run never touched.

Bad:
The program was off for an hour. After a restart every saved job looks an hour old, so all of them are reported stuck:
```python
for job in load_saved_jobs():
    if time.time() - job.started_at > JOB_TIMEOUT_SECONDS:
        report_stuck(job)
```

Good:
`started_at` is set when this run starts the job:
```python
for job in load_saved_jobs():
    job.started_at = None

for job in saved_jobs:
    if job.started_at is None:
        continue
    if time.monotonic() - job.started_at > JOB_TIMEOUT_SECONDS:
        report_stuck(job)
```

### CR-F21: Age Limits Measure From Creation
A violation is an age limit on retried work, such as dropping a job after 7 days, that measures from the last attempt instead of from when the work was created. The rule is followed when the age is measured from the creation time, which a retry never changes. Why: every retry resets the age, so work that keeps failing is retried at every start and never expires.

Bad:
Each run sets `last_attempt_at` before the next run checks it, so a job that always fails is never dropped:
```python
for job in load_saved_jobs():
    if time.time() - job.last_attempt_at > MAX_AGE_SECONDS:
        drop(job)
        continue
    job.last_attempt_at = time.time()
    retry(job)
```

Good:
```python
for job in load_saved_jobs():
    if time.time() - job.created_at > MAX_AGE_SECONDS:
        drop(job)
        continue
    job.last_attempt_at = time.time()
    retry(job)
```

### CR-F22: Close A Stream After A Failed Write
A violation is writing to a stream that carries one message at a time, such as a socket with one JSON message per line, again after a write to it failed or timed out. The rule is followed when a failed write closes the stream, so the next connection starts clean. Code that writes no such stream follows the rule. Why: a write cut off partway leaves half a message, and the next message is glued to it and misread.

Bad:
The write fails partway, the connection stays open, and the next call sends its message right after the half-sent one:
```go
if _, err := conn.Write(message); err != nil {
	return fmt.Errorf("write message: %w", err)
}
```

Good:
```go
if _, err := conn.Write(message); err != nil {
	conn.Close()
	return fmt.Errorf("write message, so the connection was closed: %w", err)
}
```

### CR-F23: Caches Keep Only Settled Results
A violation is a cache that stores the result of a step that failed because of its surroundings, such as a timeout, a killed worker, or a file another run deleted, as if the input had caused the failure. The rule is followed when only results the input decides are cached, and failures from the surroundings are retried or left out. Why: the cached failure is replayed on every later run, so a good input fails forever, and nobody can fix it without deleting the cache by hand.

Bad:
A network timeout is cached as the answer for this URL, so the link is reported broken on every later run:
```python
status = check_link(url)
cache[url] = status
```

Good:
```python
status = check_link(url)
if status in ("ok", "not_found"):
    cache[url] = status
```

### CR-F24: Elapsed Time On A Monotonic Clock
A violation is code that measures how much time has passed within one run, such as a timeout or an idle check, from wall-clock readings like `time.time()`. The rule is followed when elapsed time comes from a monotonic clock, such as `time.monotonic()`. A time saved to a file and compared after a restart needs the wall clock, since a monotonic reading means nothing after a restart. Why: when the system clock is corrected, the wall clock jumps, so a timeout fires early or never.

Bad:
If the clock is set back an hour while the loop runs, the idle check never fires:
```python
started = time.time()
if time.time() - started > IDLE_TIMEOUT_SECONDS:
    mark_idle()
```

Good:
```python
started = time.monotonic()
if time.monotonic() - started > IDLE_TIMEOUT_SECONDS:
    mark_idle()
```

### CR-F25: An Empty Or Failed Lookup Fails Closed
A violation is a security or destructive decision that treats an empty or failed lookup as permission, such as a label that starts at the lowest level and only rises with what a lookup finds, an approval hold that applies only when a lookup returns a name, an overwrite or delete that runs because a read helper turned its error into an empty result, or a setup step that carries on after it could not clear the path it needs. The rule is followed when the decision uses a read that returns its error, a lookup that returns nothing for a caller who should have entries is an error or takes the strictest outcome, the error path does nothing destructive, and a step that must remove or create something checks that it did before anything uses the result. Why: a key mismatch, a missed migration, or one failed read returns the same empty answer as "nothing there", so the bug lifts a restriction or destroys data without any error.

Bad:
`read_index` returns `[]` when the read fails, so an index that exists but can't be read is overwritten:
```python
if not read_index(index_path):
    write_index(index_path, new_entries)
```

Good:
Only a missing file counts as empty; any other read error stops before the write:
```python
try:
    existing = index_path.read_text()
except FileNotFoundError:
    existing = ""
if not existing.strip():
    write_index(index_path, new_entries)
```

### CR-F26: A Guard's Tests Include Normal Work
A violation is a check that refuses actions, such as a hook, a linter rule, or a policy, whose tests cover only the cases it refuses. The rule is followed when each refused case has an allowed case beside it that is close in spelling, such as `perl -i` next to `perl -M`, or `exit(` next to `def exit(self):`. A state the check refuses also needs a tested way back, such as restoring the file from the base. Why: an over-broad guard looks strict in review and blocks the next person doing ordinary work, and a guard that refuses every way back turns a small mistake into a stuck session.

Bad:
A guard that refuses every `perl -` command passes this test, and so does one that refuses only `-i`:
```python
def test_refuses_in_place_edit():
    assert is_refused("perl -i -pe 's/a/b/' file.txt")
```

Good:
```python
@pytest.mark.parametrize(
    ("command", "refused"),
    [
        ("perl -i -pe 's/a/b/' file.txt", True),
        ("perl -MJSON -e 'print 1'", False),
    ],
)
def test_in_place_edit(command, refused):
    assert is_refused(command) == refused
```

### CR-F27: Decide Something Is Abandoned From Evidence Every Host Can See
A violation is a sweep, reaper, or lock breaker that decides a shared resource is abandoned from evidence only one host has, such as `/proc` or a local pid, or from a timestamp the owner does not update while it works, such as a directory's own mtime, when the resource sits on storage other hosts use. The rule is followed when the owner refreshes a heartbeat the sweeper reads, or the sweeper asks the system that knows, such as the scheduler or the CI server, and any age limit is well above the heartbeat interval, or above the longest run when there is no heartbeat, with a comment that says where the number came from. Why: a check that can't see another host's process reads "not running here" as "not running", and deletes a live run's files.

Bad:
The job directory is on a shared mount, so a job running on another host has no entry in this host's `/proc`:
```python
def is_abandoned(job_dir):
    pid = int((job_dir / "pid").read_text())
    return not Path(f"/proc/{pid}").exists()
```

Good:
```python
# The owner touches the heartbeat every minute; an hour without one is a guess at "gone for good".
STALE_AFTER_SECONDS = 60 * 60

def is_abandoned(job_dir):
    heartbeat_age = time.time() - (job_dir / "heartbeat").stat().st_mtime
    return heartbeat_age > STALE_AFTER_SECONDS
```

### CR-F28: Decide On Error Types And Codes, Not On Message Text
A violation is code that decides what to do after a failure, such as whether to retry, stop, or show a hint, by searching the error message for words that code in the same repo wrote. The rule is followed when that error carries a type, a kind field, or an exit code that the deciding code reads, and the message is free to change. Matching text is kept only for words from a tool the repo doesn't control, with a sample line above each pattern (CR-A3) and a test that feeds the tool's real output through. Why: someone rewords the message for a human reader, and the decision changes with no compile error and no failing test.

Bad:
Rewording the message to "the server closed the connection; it will be retried" quietly stops the retries:
```python
def should_retry(error):
    return "connection reset" in str(error) or "try again" in str(error)
```

Good:
```python
class DeployError(Exception):
    def __init__(self, message, retryable):
        super().__init__(message)
        self.retryable = retryable

def should_retry(error):
    return error.retryable
```

### CR-F29: A Blocking Call In Async Code Holds Up Every Timeout Above It
A violation is a blocking call, such as a file read, a lock, or `time.sleep`, inside async code that runs under a timeout or cancel. The rule is followed when the call runs on a worker thread (`asyncio.to_thread`, `spawn_blocking`) or is replaced by an async one. Why: a timeout fires only when the event loop gets control back, so one blocking call removes the limit.

Bad:
The read blocks the loop, so `wait_for` can't cancel it after 30 seconds:
```python
async def load(path):
    return open(path).read()

await asyncio.wait_for(load(path), timeout=30)
```

Good:
```python
async def load(path):
    return await asyncio.to_thread(Path(path).read_text)

await asyncio.wait_for(load(path), timeout=30)
```

### CR-F30: A Guard Must Be Able To Fire On Its Real Target
A violation is a guard, such as a refusal or a validation, whose condition the real input never meets, such as a check of a field the real config never sets. Such a guard blocks merge. The rule is followed when a test feeds the guard a realistic bad case and sees it fire. Why: the guard looks like protection, so nobody checks further.

Bad:
Real configs nest the mode under `server`, so this refusal never runs:
```python
if config.get("mode") == "unsafe":
    sys.exit("ERROR: unsafe mode is not allowed here")
```

Good:
```python
if config.get("server", {}).get("mode") == "unsafe":
    sys.exit("ERROR: unsafe mode is not allowed here; set server.mode to safe")
```

## CR-G: Arguments and CLI design

### CR-G1: Arguments At The Top
A violation is a flag defined outside the single argument-parsing block at the top of the file, a default set at a call site, or state derived from the arguments in several scattered places. The rule is followed when every flag is defined in one block at the top and derived state is computed right after it. Code with no command-line arguments follows the rule.

Bad:
```python
def fetch_report(timeout=None):
    if timeout is None:
        timeout = 30

use_scheduler = args.scheduler is not None
...
use_remote = args.host is not None
```

Good:
```python
def parse_args():
    parser = argparse.ArgumentParser()
    # 30s is roughly double the slowest response measured against this endpoint (~14s).
    parser.add_argument("--timeout", type=int, default=30, help="Seconds to wait before giving up")
    parser.add_argument("--scheduler", help="Scheduler to submit through; runs locally when omitted")
    parser.add_argument("--host", help="Host to run on; runs locally when omitted")
    return parser.parse_args()

args = parse_args()
use_scheduler = args.scheduler is not None
use_remote = args.host is not None
```

### CR-G2: Useful Defaults
A violation is a flag that makes the common case opt-in, such as a `--cleanup` that is off unless passed when cleanup is what users normally want. The rule is followed when the default is the normal use and a `--no-` form turns it off. Code with no flags follows the rule.

Bad:
```python
parser.add_argument("--cleanup", action="store_true", help="Delete the scratch directory when done")
```

Good:
```python
parser.add_argument("--cleanup", action=argparse.BooleanOptionalAction, default=True, help="Delete the scratch directory when done")
```

### CR-G3: Argument Types
A violation is a value-taking argument that is not a string, such as a count or a path, declared without a type, so the parser hands back a string. Boolean flags are exempt, and `type=bool` is itself a violation because `bool("False")` is `True`. Code with no typed arguments follows the rule.

Bad:
```python
parser.add_argument("--timeout", help="Seconds to wait before giving up")
parser.add_argument("--config", help="Config file to read")
```

Good:
```python
parser.add_argument("--timeout", type=int, help="Seconds to wait before giving up")
parser.add_argument("--config", type=Path, help="Config file to read")
```

### CR-G4: Errors To Stderr
A violation is a script that prints warnings, errors, or progress to stdout. The rule is followed when stdout holds only the result and everything else goes to stderr. Why: anyone piping the output into another command gets the messages mixed into the data.

Bad:
Piping this into another command passes the skip message along as if it were a host name:
```python
for host in hosts:
    if not host.reachable:
        print(f"Skipping {host.name}: unreachable")
        continue
    print(host.name)
```

Good:
```python
for host in hosts:
    if not host.reachable:
        print(f"Skipping {host.name}: unreachable", file=sys.stderr)
        continue
    print(host.name)
```

### CR-G5: No Prompt Without A Terminal
A violation is a script that asks a question on stdin when stdin is not a terminal, such as under cron or in CI. The rule is followed when the script offers a flag like `--yes` and exits with an error naming that flag when it would otherwise prompt with no terminal. Why: with no terminal the prompt either hangs forever or reads an empty answer and takes a default nobody chose.

Bad:
```python
if input("Delete 40 files? [y/N] ") != "y":
    sys.exit(1)
```

Good:
```python
if not args.yes:
    if not sys.stdin.isatty():
        sys.exit("ERROR: refusing to delete without a terminal, pass --yes")
    if input("Delete 40 files? [y/N] ") != "y":
        sys.exit(1)
```

### CR-G6: Related Settings Fall Back Together
A violation is a group of settings that only make sense together, such as an address and its token or the fields of one identity, where each setting falls back to another source on its own. The rule is followed when one key setting picks the source, and the whole group is read from that source or the code fails with a message naming the missing fields. Why: a field-by-field fallback can join half of one identity to half of another, and nothing in the output shows the mix.

Bad:
With only `AGENT_SOCKET` set, this connects to the new socket with the old token and the old admin role:
```python
socket_path = os.environ.get("AGENT_SOCKET") or os.environ.get("LEGACY_SOCKET")
token = os.environ.get("AGENT_TOKEN") or os.environ.get("LEGACY_TOKEN")
role = os.environ.get("AGENT_ROLE") or os.environ.get("LEGACY_ROLE")
```

Good:
```python
AGENT_FIELDS = ("SOCKET", "TOKEN", "ROLE")

def agent_settings():
    prefix = "AGENT_" if "AGENT_SOCKET" in os.environ else "LEGACY_"
    missing = [prefix + field for field in AGENT_FIELDS if prefix + field not in os.environ]
    if missing:
        sys.exit(f"ERROR: agent settings come from {prefix}*, but {missing} are unset; set them or unset {prefix}SOCKET")
    return {field.lower(): os.environ[prefix + field] for field in AGENT_FIELDS}
```

## CR-H: Tests

### CR-H1: Useful Tests
A violation is a test that only proves the language or a library works, or that repeats coverage another test already has. The rule is followed when every test would fail if the behavior it covers broke. Code with no tests follows the rule.

Bad:
This only proves Python dicts work, not that anything you wrote works:
```python
def test_config_lookup():
    config = {"timeout": 30}
    assert config["timeout"] == 30
```

Good:
```python
def test_parse_rejects_unknown_field():
    with pytest.raises(ValueError, match="unknown field 'retrys'"):
        parse_config(config_with_typo)
```

### CR-H2: Assert The Behavior
A violation is a test that runs code but asserts nothing, or asserts something that cannot fail or does not match what the test claims to check, such as a test named for sorting that only checks the length. The rule is followed when every test asserts the result it is named for. A test that expects an error or a non-zero exit also checks the message or field that says which error, so a failure for some other reason, such as broken setup, does not pass it. Code with no tests follows the rule. Why: a test that cannot fail reports a pass whether the code works or not.

Bad:
The name promises sorted output, but any list of three items passes:
```python
def test_sort_records():
    result = sort_records([3, 1, 2])
    assert len(result) == 3
```

Good:
```python
def test_sort_records():
    assert sort_records([3, 1, 2]) == [1, 2, 3]
```

### CR-H3: Names Match Bodies
A violation is a test whose name describes a different case or outcome than the body checks, such as a name that says "rejects" over a body that asserts success. The rule is followed when reading only the test name tells you what input the body uses and what it asserts. Code with no tests follows the rule. Why: the test name is what shows up in a failure report, so a wrong name sends the reader to debug the wrong behavior.

Bad:
The name says empty input is rejected, but the body checks a normal value:
```python
def test_parse_port_rejects_empty():
    assert parse_port("8080") == 8080
```

Good:
```python
def test_parse_port_rejects_empty():
    with pytest.raises(ValueError):
        parse_port("")
```

### CR-H4: Observable Behavior
A violation is a test that asserts on how the code works instead of what it produces: call counts on mocks, private attributes, or the order of internal calls. A test that mocks every interesting part and then checks the mocks were called is the same violation. The rule is followed when the test asserts on return values, raised errors, files written, or other output a caller can see. Mocks are fine at the edges, such as a network call. Code with no tests follows the rule. Why: a test tied to internals breaks on every correct refactor and still passes when the output is wrong.

Bad:
This passes even if the total is wrong, and fails if the loop is rewritten:
```python
def test_cart_total():
    with patch("cart.add_price") as add_price:
        cart_total([10, 20])
    assert add_price.call_count == 2
```

Good:
```python
def test_cart_total():
    assert cart_total([10, 20]) == 30
```

### CR-H5: Private Test Files
A violation is a test that writes to a fixed path or reads files another test left behind. The rule is followed when every file the test touches is under its own temp directory. Why: two copies running at once overwrite each other, and a stale file can make a broken test pass.

Bad:
```python
def test_save_results():
    save_results("/tmp/results.json", [1, 2])
    assert json.loads(Path("/tmp/results.json").read_text()) == [1, 2]
```

Good:
```python
def test_save_results(tmp_path):
    results_json = tmp_path / "results.json"
    save_results(results_json, [1, 2])
    assert json.loads(results_json.read_text()) == [1, 2]
```

### CR-H6: No Real Network
A violation is a unit test that makes a real network call. The rule is followed when the call is replaced with a stub that returns a fixed response. Tests marked as integration tests are exempt. Why: the test fails whenever the server is slow or down, which the change did not cause.

Bad:
```python
def test_latest_version():
    assert latest_version("https://example.com/releases") == "2.1.0"
```

Good:
```python
def test_latest_version(monkeypatch):
    monkeypatch.setattr(releases, "fetch_json", lambda url: [{"version": "2.1.0"}])
    assert latest_version("https://example.com/releases") == "2.1.0"
```

### CR-H7: Fixed Clock
A violation is a test whose result depends on today's date, the current time, or how long a step takes. The rule is followed when the test passes the time in or freezes the clock. A test that must check how run time grows compares sizes far apart with a wide ratio, such as allowing 16 times the time for 8 times the input, where quadratic work takes 64 times. Why: a time-dependent test passes today and fails at midnight, at month end, or on a slow machine.

Bad:
This passes until 2030:
```python
def test_is_expired():
    assert not is_expired(expires=datetime(2030, 1, 1))
```

Good:
```python
def test_is_expired():
    assert not is_expired(expires=datetime(2030, 1, 1), now=datetime(2029, 12, 31))
```

### CR-H8: Red-Green Fixes
A violation is a bug fix with no test that fails without it. The rule is followed when the fix is done red-green-refactor: a test that reproduces the bug fails first (red), the fix makes it pass (green), and any cleanup keeps it passing (refactor). A fix to glue code that the language guide leaves untested, where no pure decision can be pulled out of it, may ship without a test if the commit message says so. Why: a test written after the fix may never have failed, so nobody knows it catches the bug.

Bad:
The empty-input fix ships with no test:
```python
def average(values):
    if not values:
        return 0
    return sum(values) / len(values)
```

Good:
The test was written first and failed with `ZeroDivisionError` until the fix went in:
```python
def test_average_of_empty_list_is_zero():
    assert average([]) == 0
```

### CR-H9: No Leaked State
A violation is a test whose result depends on the host or on what another test left behind: environment variables, the current directory, module globals, or which tools are installed. The rule is followed when the test sets what it needs itself, through fixtures that undo the change afterward. Why: the test passes on the author's machine and fails in CI, or fails only when it runs after one particular test.

Bad:
Fails on any machine that sets `XDG_CACHE_HOME`:
```python
def test_default_cache_dir():
    assert default_cache_dir() == Path.home() / ".cache" / "my-tool"
```

Good:
```python
def test_default_cache_dir(monkeypatch, tmp_path):
    monkeypatch.delenv("XDG_CACHE_HOME", raising=False)
    monkeypatch.setenv("HOME", str(tmp_path))
    assert default_cache_dir() == tmp_path / ".cache" / "my-tool"
```

### CR-H10: Property Tests For Untrusted Input
A violation is code that parses, renders, or sanitizes input from outside the program, such as a Markdown renderer or a query parser, whose tests are only hand-picked example inputs. The rule is followed when a seeded random test also feeds it many generated inputs and asserts a property on every output, such as "never throws" or "every attribute value is quoted and free of markup"; code that handles no outside input follows the rule. Why: each fix for one bad input can open a hole for the next, and hand-picked examples only find the holes someone thought of.

Bad:
Two attacks someone thought of; a third that nests a link inside a URL still gets through:
```python
def test_render_escapes_script():
    assert "<script>" not in render_comment("<script>x</script>")

def test_render_blocks_javascript_links():
    assert 'href="javascript:' not in render_comment("[x](javascript:alert(1))")
```

Good:
```python
COMMENT_PIECES = ["<script>", "[link](", "https://x.com", ")", "`", "**", "\n", "plain text"]

def test_render_output_is_safe_for_any_comment():
    fixed_rng_seed = 42
    generator = random.Random(fixed_rng_seed)
    # 2000 comments render in under a second and cover combinations nobody writes by hand.
    for _ in range(2000):
        comment = "".join(generator.choices(COMMENT_PIECES, k=generator.randint(1, 50)))
        html = render_comment(comment)
        assert is_safe_html(html), f"unsafe output for {comment!r}"
```

### CR-H11: One Test Per Condition
A violation is a check with several conditions, such as an access rule that allows admins, public items, or listed readers, or several filters spread across functions that together keep one user's data from another, whose tests cover only some of them. The rule is followed when each condition has a test that passes only because of that condition, so removing the condition makes that test fail; code with no multi-condition check follows the rule. A test a reviewer prescribes follows this rule too: before suggesting it, check that it fails when each part of the fix is removed. Why: a dropped condition still leaves a passing suite, so a refactor can quietly remove access, or grant it, with nobody noticing.

Bad:
Deleting `user.is_admin` or `document.is_public` from the rule leaves this test passing:
```python
def can_view(user, document):
    return user.is_admin or document.is_public or user.id in document.reader_ids

def test_can_view():
    assert can_view(reader, private_document)
    assert not can_view(stranger, private_document)
```

Good:
```python
def test_admin_can_view_private_document():
    assert can_view(admin, private_document)

def test_anyone_can_view_public_document():
    assert can_view(stranger, public_document)

def test_listed_reader_can_view_private_document():
    assert can_view(reader, private_document)

def test_stranger_cannot_view_private_document():
    assert not can_view(stranger, private_document)
```

### CR-H12: Tests Fail, They Do Not Hang
A violation is a test that waits forever when the code under test breaks, such as one that runs a command, reads from a pipe or FIFO, or waits on a child process with no deadline. The rule is followed when every step that can block runs under a deadline, and missing the deadline kills what the test started (CR-F12) and fails the test. Tests with no step that can block follow the rule. Why: a hung suite looks like a slow suite, and nobody learns which test broke.

Bad:
If `sync-reports` stops exiting, this test and the whole suite hang:
```python
def test_sync_reports_exits_cleanly(tmp_path):
    result = subprocess.run(["./sync-reports", str(tmp_path)])
    assert result.returncode == 0
```

Good:
```python
# As of 2026-10-21 sync-reports finishes in under 1s; 10s leaves room for a loaded CI host.
SYNC_TIMEOUT_SECONDS = 10

def test_sync_reports_exits_cleanly(tmp_path):
    process = subprocess.Popen(["./sync-reports", str(tmp_path)], start_new_session=True)
    try:
        returncode = process.wait(timeout=SYNC_TIMEOUT_SECONDS)
    except subprocess.TimeoutExpired:
        os.killpg(process.pid, signal.SIGKILL)
        process.wait()
        pytest.fail(f"sync-reports did not exit in {SYNC_TIMEOUT_SECONDS}s")
    assert returncode == 0
```

### CR-H13: Match The Stable Part Of Tool Output
A violation is a test that matches another tool's full output word for word, such as a compiler error or a query plan, or a check that output must not contain something, loosened until bad output passes it. The rule is followed when the test matches only the words that carry the meaning, each must-not-contain check still fails on the output it exists to catch, and output from your own program is still matched exactly (CR-H2). Tests that check no other tool's output follow the rule. Why: an exact match on text you don't control breaks on another machine or the next upgrade, and a check loosened too far passes on the bug it was written for.

Bad:
GNU `cp` uses curly quotes in a UTF-8 locale and macOS `cp` uses none, so this passes on one machine only:
```python
def test_copy_reports_missing_file(tmp_path):
    result = run_backup(tmp_path / "missing.txt")
    assert result.stderr == "cp: cannot stat 'missing.txt': No such file or directory\n"
```

Good:
```python
def test_copy_reports_missing_file(tmp_path):
    result = run_backup(tmp_path / "missing.txt")
    assert "missing.txt" in result.stderr
    assert "No such file or directory" in result.stderr
```

### CR-H14: Old-Version Fixtures Come From Old Code
A violation is a test that fakes an older version of saved data, such as a database or config file, by changing the version number on data the current code created. The rule is followed when the fixture is built the way the older version built it, such as running only the migrations up to that version. Tests with no old-version fixtures follow the rule. Why: the faked fixture already has everything added since that version, so the upgrade under test runs on data that already has the change and passes whether or not it works.

Bad:
The database already has every column added since version 1, so the upgrade has nothing to do and the test passes either way:
```python
def test_upgrade_from_v1(tmp_path):
    db = create_database(tmp_path / "app.db")
    db.execute("PRAGMA user_version = 1")
    upgrade(db)
    assert "email" in get_column_names(db, "users")
```

Good:
```python
def test_upgrade_from_v1(tmp_path):
    db = create_database(tmp_path / "app.db", up_to_version=1)
    upgrade(db)
    assert "email" in get_column_names(db, "users")
```

### CR-H15: Every Test Runs In Some Job
A violation is a test target, such as a Makefile rule or a CI step, that names each test file it runs, or a test the default run skips, such as a Rust `#[ignore]`, a skip unless an environment variable is set, or a marker the default run deselects, that no CI job runs. The rule is followed when the target runs every file matching the naming pattern, such as `tests/test_*.py`, so a new test file runs without anyone editing the target, and a CI job, even a scheduled one, runs every off-by-default test by selecting its marker and fails when it selects none. Until that job exists, the change's description says the behavior was checked only by hand, and names the host, the date, and the command. Repos with no test target follow the rule. Why: a list of names silently skips every test file added after it, and an off-by-default test can start failing while every pipeline stays green, so the suite keeps passing while tests never run.

Bad:
`test_upload.py` was added later and never runs:
```make
test:
	python -m pytest tests/test_config.py tests/test_report.py
```

Good:
```make
test:
	python -m pytest tests/
```

### CR-H16: Add Tests To The Existing Suite
A violation is a change that adds a new test file for a small fix or feature when a test file for the same code already exists. The rule is followed when the new cases go into the existing file, and a new file starts only for new code or when the existing file would need setup the new tests don't share. Changes that add no tests follow the rule. Why: a test file per change scatters the tests for one piece of code across the repo, so the next person has to find them all before they can change it.

Bad:
```text
tests/test_report.py
tests/test_report_empty_input.py
tests/test_report_utf8.py
```

Good:
```text
tests/test_report.py
```

### CR-H17: Negative Tests Show They Ran
A violation is a test that checks something did not happen, such as no email sent or no warning shown, without first checking that the code reached the point where it would have happened. The rule is followed when the test asserts a sign that the path ran, such as a call the fake recorded, before it asserts the absence. Why: a fake that answers in the wrong format, or a slow setup, stops the code early, and the test passes without testing anything.

Bad:
The fake returns `{}` where the code expects a list, so the code stops before the branch the test means to cover, and the test passes anyway:
```python
fake_api.set_body("GET /discounts", {})
checkout.handle(free_order)
assert fake_api.emails_sent() == []
```

Good:
```python
fake_api.set_body("GET /discounts", [])
checkout.handle(free_order)
assert fake_api.num_requests("GET /discounts") == 1
assert fake_api.emails_sent() == []
```

### CR-H18: Test Data Cannot Collide With Real Data
A violation is a test that writes records into state that real data also uses, with ids or names a real record can take. The rule is followed when the test's records use values real data never has, such as ids that start with `test-`. Why: when real ids shift, the test overwrites or deletes the record it meant to keep, and fails for no reason anyone can see.

Bad:
The test writes jobs 1 to 50. A real job with id 7 already exists, so the test overwrites it:
```python
for job_id in range(1, 51):
    write_job(queue_dir, job_id)
```

Good:
```python
for index in range(1, 51):
    write_job(queue_dir, f"test-job-{index}")
```

### CR-H19: Tests That Share A Resource Lock It Themselves
A violation is a test that only passes when the test runner keeps it apart from other tests, through runner settings such as a serial group, a `pytest-xdist` mark, or a CI job that runs one file at a time. The rule is followed when the test takes the shared resource for itself, such as its own port or temp dir, so any runner can run it beside the others. Why: a developer who runs the plain runner sees failures that CI never shows, and a change to the CI settings brings the races back.

Bad:
Both tests start a server on port 8080. They pass in CI only because the CI config runs them one at a time, and they fail when run in parallel:
```python
def test_server_starts():
    server = start_server(port=8080)
    ...

def test_server_stops():
    server = start_server(port=8080)
    ...
```

Good:
Each test asks the OS for a free port, so nothing is shared:
```python
def test_server_starts():
    server = start_server(port=0)
    ...
```

### CR-H20: A Test Gate Reads Results The Tests Can't Write
A violation is a gate that accepts a test run on its exit code, on a report file the test process can write, such as a junit XML or a coverage file, or on how many tests were collected, passed, or skipped. The rule is followed when the gate captures the runner's output itself, requires the runner's own final summary line, compares the set of test ids that passed with the set at the merge base and fails for each missing id, allows a moved or renamed test only through a documented mapping, and writes any report to a path the tests aren't told about. Gates that run no tests follow the rule. Why: code under test runs in the runner's process, so it can end the run early with exit 0 or write the report itself, and a count stays the same when broken tests are hidden and the same number of empty ones are added.

Bad:
A test that calls `os._exit(0)`, or a failing test swapped for an empty one, passes this gate:
```python
result = subprocess.run([sys.executable, "-m", "pytest", "tests/"], check=False)
if result.returncode != 0:
    sys.exit("ERROR: tests failed; run pytest tests/ to see which")
```

Good:
```python
# ===== 3 passed, 1 skipped in 0.12s =====
SUMMARY_LINE = re.compile(r"^=+ .* in [0-9.]+s.* =+$")

result = subprocess.run([sys.executable, "-m", "pytest", "-rA", "tests/"], capture_output=True, text=True, check=False)
lines = result.stdout.splitlines()
passed = {line.split()[1] for line in lines if line.startswith("PASSED ")}
missing = sorted(expected_test_ids - passed)
if result.returncode != 0 or not lines or not SUMMARY_LINE.match(lines[-1]) or missing:
    sys.exit(f"ERROR: test gate exit {result.returncode}, missing {missing}; run pytest -rA tests/ and restore them")
```

### CR-H21: Check Behavior With Tests, Not By Searching Source Text
A violation is a CI check that enforces how code behaves by searching its source text, such as grepping for a forbidden function or for one call before another, where a test, a type, or a lint rule could check the behavior. The rule is followed when a test that runs the code checks the property, or the wrong use fails to compile, such as a type only the safe constructor returns, or a linter's own rule catches it. A text search is fine for things that are only text, such as a banned word in docs or a version string kept in sync; it then has a sample line above every pattern (CR-A3) and a self-test that makes it fail. A source search that must stay matches a structure, such as a function or test name, not an error message's wording, and a reworded regression must still fail it. Why: one call has many spellings in source, so the check either rejects correct code or misses another spelling, and the team trusts it as proof either way.

Bad:
`Client.subscribe(client, "orders.*")` skips the permission check, and this search doesn't see it:
```python
for source_file in Path("src").rglob("*.py"):
    if re.search(r"\bclient\.subscribe\(", source_file.read_text()):
        sys.exit(f"ERROR: {source_file} calls client.subscribe directly; use checked_subscribe")
```

Good:
The check moves inside `subscribe`, and a test shows every caller gets it, however the call is spelled:
```python
def test_subscribe_without_permission_is_refused():
    client = Client(FakeBroker(), permissions=set())
    with pytest.raises(PermissionDenied):
        client.subscribe("orders.*")
```

### CR-H22: A Builder And Its Parser Are Tested As A Round Trip
A violation is code that builds a string or record that another part of the system parses, such as an address, a subject, a token, or a message envelope, with no test that feeds the builder's output to the real parser. The rule is followed when a test builds each kind of value with the production builder and checks that the production parser reads back the same fields, and the format is written down once, in the doc both sides link. Why: each side's tests check it against its own author's reading of the format, so both pass until the two meet in production.

Bad:
The builder writes an account name and the parser expects a numeric user id, yet both tests pass:
```python
def test_build_subject():
    assert build_subject("alice", "orders") == "inbox.alice.orders"

def test_parse_subject():
    assert parse_subject("inbox.1001.orders") == {"uid": 1001, "topic": "orders"}
```

Good:
This fails on the same code, because the parser can't read what the builder wrote:
```python
def test_subject_round_trip():
    subject = build_subject("alice", "orders")
    assert parse_subject(subject) == {"account": "alice", "topic": "orders"}
```

### CR-H23: Build And Test For Every Target And Runtime The Code Runs On
A violation is code that more than one target or runtime will build or run, such as a body per OS behind `#[cfg(target_os = ...)]`, Go build tags, or `#ifdef`, or a script run by both the system Python and a venv, where CI builds or tests it for only one of them, checks the others by reading their text, or turns a check off when it can't parse a file under one version. The rule is followed when CI compiles each target the code ships for, such as `cargo check --target <TRIPLE>` or `GOOS=<OS> go vet ./...`, runs the tests under each interpreter version that runs the code in use, says which targets run tests and which are only compiled, and a parse or import that fails under one version fails the check. Code with one body and one runtime follows the rule. Why: a type error, a renamed library item, or a syntax or stdlib change in a body or version CI never builds passes every pipeline and fails on the first machine of that kind, and a check that turns itself off when it can't parse fails open for exactly the files it can't read.

Bad:
The hooks also run under the host's Python 3.9, where `str | None` in a signature fails on import, but the suite runs only under 3.12:
```make
test:
	python3.12 -m pytest tests/
```

Good:
```make
# The hooks run under the host's python3.9 and under the agent runtime's python3.12.
test:
	python3.9 -m pytest tests/
	python3.12 -m pytest tests/
```

### CR-H24: A Fake Answers The Way The Real Dependency Does
A violation is a test whose fake returns a value, error, status code, or message that the real dependency never produces for the same case, so the test passes through a branch production can't reach. The rule is followed when the fake's answer is copied from the real dependency, from its source or a captured response, or when a second test drives the same case through the real component, such as the real decoder or error mapping. Why: the test passes against the stand-in, the fix ships, and the branch it covers never runs.

Bad:
`urllib` reports a rate limit as `HTTPError` with code 429, never as `RateLimitError`, so the retry this fake tests never runs in production:
```python
class FakeClient:
    def get(self, url):
        raise RateLimitError(url)
```

Good:
```python
class FakeClient:
    def get(self, url):
        raise urllib.error.HTTPError(url, 429, "Too Many Requests", hdrs=None, fp=None)
```

### CR-H25: A Fake Can Fail Where The Real Dependency Can
A violation is a test of an error, retry, or rollback path whose fake can't fail or refuse the way that path needs. The rule is followed when the fake can take the path and the test asserts the path ran. Why: the test passes, its name says the error path is covered, and that path never ran. CR-H24 covers a fake that answers unlike the real dependency.

Bad:
The fake never fails, so the retry this test is named for never runs:
```python
class FakeStore:
    def write(self, record):
        self.records.append(record)

def test_write_retries_on_failure():
    store = FakeStore()
    save_with_retry(store, record)
    assert store.records == [record]
```

Good:
```python
class FlakyStore(FakeStore):
    def __init__(self, failures):
        super().__init__()
        self.failures = failures

    def write(self, record):
        if self.failures:
            self.failures -= 1
            raise StoreUnavailable()
        super().write(record)

def test_write_retries_on_failure():
    store = FlakyStore(failures=2)
    save_with_retry(store, record)
    assert store.records == [record] and store.failures == 0
```


### CR-H26: Tests Of A Guard Say How It Refuses, Check Every Changed Field, And Try The Limits
A violation is a test of code that refuses bad input or changes several fields, when the test accepts "nothing changed" as a refusal without checking for the error, asserts only some of the fields the step changes, or never tries zero, a negative, a fraction, and a value just past each limit. The rule is followed when a refusal test asserts the error and the unchanged state, a success test asserts every field the step changes, and each limit has a test on both sides of it. Code with no guard and no multi-field step follows the rule. Why: in one outside test, 92 defects were planted in an agent's work and 7 passed its tests. Four passed because a silent return counted as a refusal, two because no test tried the value that exposes them, and one because no test named a field the step changes.

Bad:
`withdraw(account, -50)` raises the balance to 150, an over-limit request returns silently, and nothing counts the withdrawal. This test passes anyway:
```python
def withdraw(account, amount):
    if amount > account.balance:
        return
    account.balance -= amount

def test_withdraw():
    account = Account(balance=100)
    withdraw(account, 500)
    assert account.balance == 100
    withdraw(account, 30)
    assert account.balance == 70
```

Good:
```python
def withdraw(account, amount):
    if amount <= 0 or amount > account.balance:
        raise ValueError(f"cannot withdraw {amount} from a balance of {account.balance}")
    account.balance -= amount
    account.withdrawals += 1

@pytest.mark.parametrize("amount", [0, -50, 100.01])
def test_withdraw_refuses_bad_amount(amount):
    account = Account(balance=100)
    with pytest.raises(ValueError):
        withdraw(account, amount)
    assert (account.balance, account.withdrawals) == (100, 0)

def test_withdraw_whole_balance():
    account = Account(balance=100)
    withdraw(account, 100)
    assert (account.balance, account.withdrawals) == (0, 1)
```

## CR-I: Security

### CR-I1: Secrets Off The Command Line
A violation is a password, token, or other secret passed as a command-line argument, such as `curl -u user:$PASSWORD`, `--token $TOKEN`, or `mysql -p$PASSWORD`; an option of your own tool that takes a secret as its value; or an error or log line that prints a secret unredacted. The rule is followed when secrets travel through the environment, stdin, or a file, and printed values have the secret part redacted (CR-F5). Code that handles no secrets follows the rule. Why: arguments are visible to every user in `ps -ef` and land in shell history.

Bad:
```python
parser.add_argument("--token", help="API token for the upload")

shell.run(["report-tool", "--token", api_token, "--upload", str(report_file)])
```

Good:
```python
parser.add_argument("--token-file", type=Path, help="File holding the API token; defaults to $API_TOKEN")

env = os.environ | {"API_TOKEN": api_token}
shell.run(["report-tool", "--upload", str(report_file)], env=env)
```

### CR-I2: No Shell True
A violation is a subprocess started through a shell with an interpolated string, such as `shell=True`, `os.system`, Ruby's `system` or backticks with one interpolated string, `eval`, or `bash -c "$command"`. The rule is followed when subprocesses take a list of arguments. In a bash script, running a command directly with quoted variables follows the rule. Code that starts no subprocesses follows the rule.

Bad:
An `author` of `x; rm -rf ~` runs as a second command:
```python
subprocess.run(f"git log --author={author}", shell=True, check=True)
```

Good:
```python
shell.run(["git", "log", f"--author={author}"])
```

### CR-I3: Secret Storage
A violation is writing a secret to a file that outlives the run, such as caching a token on disk. The rule is followed when secrets stay in memory or are read fresh from an existing credential file each run. A `mktemp` file removed in an exit trap is allowed, since it is owner-only and gone when the run ends (BASH.md, Safety). Code that handles no secrets follows the rule.

Bad:
Caching the token to skip the next login leaves it on disk:
```python
token_cache.write_text(api_token)
```

Good:
Read it fresh each run and keep it in memory:
```python
api_token = os.environ["API_TOKEN"]
```

### CR-I4: No Nested Repetition In Regexes
A violation is a regex run on input from outside the program that repeats a group which itself repeats, such as `(a+)+` or `([a-z0-9]+\.?)+`, or that repeats alternatives that can match the same text, such as `(a|ab)*`. The rule is followed when every part of the pattern can match a given piece of text in only one way; code with no regex on outside input follows the rule. Why: when such a pattern fails to match, the regex engine tries every way to split the text before giving up, so a short crafted string can take seconds or hang.

Bad:
A 27-character address ending in "!" takes 2 seconds to reject, and each extra character doubles it:
```python
COMPANY_EMAIL_PATTERN = re.compile(r"^([a-z0-9]+\.?)+@example\.com$")
```

Good:
Every repeated part starts with a dot, so a run of letters can only be matched one way:
```python
COMPANY_EMAIL_PATTERN = re.compile(r"^[a-z0-9]+(\.[a-z0-9]+)*@example\.com$")
```

### CR-I5: Linear Work On Untrusted Input
A violation is a loop over input from outside the program that recounts, rescans, or copies the whole input on every pass, or code whose output can grow far faster than its input, such as a table renderer that repeats a wide header for every row, with no cap on the output size. The rule is followed when the loop counts any total once before it starts and updates it as it goes, and output that can grow faster than the input stops at a stated size; code that handles no outside input follows the rule. Why: the work grows with the square of the input, so one oversized message takes seconds to process and stalls everyone who loads it, while tests with normal-sized input never notice.

Bad:
Every pass re-encodes the whole comment to measure it, so trimming a 136 KB comment to a 200-byte preview takes 2 seconds:
```python
def preview(comment, max_bytes):
    while len(comment.encode()) > max_bytes:
        comment = comment[:-1]
    return comment
```

Good:
```python
def preview(comment, max_bytes):
    num_bytes = len(comment.encode())
    end = len(comment)
    while num_bytes > max_bytes:
        end -= 1
        num_bytes -= len(comment[end].encode())
    return comment[:end]
```

### CR-I6: Least-Privilege Credentials
A violation is code that holds a credential with more power than its job needs and limits itself in its own code, such as a report that only reads but logs in to the database as an admin and checks each query itself. The rule is followed when the credential itself is limited, through a token scoped to the job or an account the server restricts; code that holds no credentials follows the rule. Why: a limit in the caller's code disappears with one bug or one tricked agent, while a limit on the credential holds no matter what the code does.

Bad:
The admin login can drop tables; only the prefix check stands in the way, and `SELECT 1; DROP TABLE orders` passes it:
```python
def run_report(query):
    if not query.lstrip().upper().startswith("SELECT"):
        raise PermissionError("reports may only read")
    return connect(user="admin", password=os.environ["ADMIN_PASSWORD"]).execute(query)
```

Good:
The `report_reader` account can only read, and the database refuses anything else:
```python
def run_report(query):
    return connect(user="report_reader", password=os.environ["REPORT_READER_PASSWORD"]).execute(query)
```

### CR-I7: Secrets Out Of Output
A violation is printing a password, token, or other secret to the terminal or a log, including in error messages and debug output. That includes hiding it by searching for its value and replacing it, such as `line.replace(password, "***")`, and hiding it in one type's debug output while other structs, environment lists, or generated types the value is copied into still print it. The rule is followed when the output names the account or where the secret is kept but never contains the secret itself, the message is built only from fields known to be safe or whole fields are replaced by name before formatting, and every type the secret is copied into hides it, or a test formats each of those types and checks that the secret doesn't appear. Code that prints no secrets follows the rule. Why: terminal scrollback, screen shares, recordings, and CI logs keep whatever was printed, long after the run ends. Replacing by value mangles every other match of a short secret, which reveals its characters, and misses encoded forms, and the copy that still prints the secret is the one that ends up in a log.

Bad:
```python
log.info("connecting to %s with token %s", api_url, api_token)
```

Good:
```python
log.info("connecting to %s as %s", api_url, account_name)
```

### CR-I8: Same Answer For Unknown Accounts
A violation is a login, password reset, or lookup by name that answers an unknown account differently from a real account with a wrong password, whether in the message, the status, the response time, or a lockout only real accounts can reach. The rule is followed when an unknown name gets the same answer, takes as long, and counts toward the same rate limit; code with no lookup by account name follows the rule. Why: any difference tells an attacker which accounts exist, which is the first step to guessing their passwords.

Bad:
Each failure tells the caller something different, and an unknown name returns before the slow password check:
```python
def log_in(username, password):
    user = db.find_user(username)
    if user is None:
        raise Unauthorized("no such user")
    if is_locked_out(user.id):
        raise TooManyRequests("try again later")
    if not bcrypt.checkpw(password, user.password_hash):
        raise Unauthorized("wrong password")
    return user
```

Good:
```python
# Hashed at the same cost as real passwords, so an unknown name takes as long to reject.
UNKNOWN_USER_HASH = bcrypt.hashpw(b"no account has this password", bcrypt.gensalt())

def log_in(username, password):
    account_key = username.lower()
    if is_locked_out(account_key):
        raise TooManyRequests("try again later")
    record_attempt(account_key)
    user = db.find_user(username)
    password_hash = user.password_hash if user else UNKNOWN_USER_HASH
    password_matches = bcrypt.checkpw(password, password_hash)
    if user is None or not password_matches:
        raise Unauthorized("wrong username or password")
    return user
```

### CR-I9: Cap Captured Output
A violation is capturing a child process's output into memory with no size limit, such as `capture_output=True` on a tool the code does not control. The rule is followed when the output goes to a temp file and only up to a stated limit is read back, and anything past the limit is refused with a message saying so. Code that captures no child output follows the rule. Why: one runaway child prints gigabytes and pushes a long-running server out of memory.

Bad:
```python
output = subprocess.run(["./check-tool"], capture_output=True).stdout
```

Good:
```python
# As of 2026-10-21 the largest report check-tool prints is ~40 KB, so 1 MB is far past it.
MAX_OUTPUT_BYTES = 1_000_000

with tempfile.TemporaryFile() as output_file:
    subprocess.run(["./check-tool"], stdout=output_file)
    output_file.seek(0)
    output = output_file.read(MAX_OUTPUT_BYTES + 1)
if len(output) > MAX_OUTPUT_BYTES:
    sys.exit(f"ERROR: ./check-tool printed more than {MAX_OUTPUT_BYTES} bytes; run it by hand to see why")
```

### CR-I10: Build Paths From Stored Names
A violation is a file path built from a name the caller sent, such as `REPORTS_DIR / name`, when the code looked up the record some other way, or a stored name used in a path without checking it is one plain path part. The rule is followed when the path uses the name saved in the record and the code refuses a name that is empty, `.`, `..`, or contains `/`. Code that builds no paths from names follows the rule. Why: a case-insensitive lookup finds `alice` from `Alice` and then reads the wrong folder, and a name like `..` climbs out of the directory.

Bad:
The lookup ignores case, so `Alice` finds user `alice` and then lists an empty `Alice/` folder:
```python
user = db.find_user(name)
report_dir = REPORTS_DIR / name
```

Good:
```python
user = db.find_user(name)
if user.name in ("", ".", "..") or "/" in user.name:
    sys.exit(f"ERROR: user name {user.name!r} is not a plain directory name; rename the account")
report_dir = REPORTS_DIR / user.name
```

### CR-I11: Refuse Links And Special Files In Shared Directories
A violation is opening a file in a directory that other users or processes can write to without refusing symlinks, hard links, and anything that is not a regular file. The rule is followed when the open uses no-follow and non-blocking flags, and a check on the open file confirms it is a regular file with one link and the expected owner. Code that opens no files in shared directories follows the rule. Why: a planted link makes the code read or overwrite any file its account can reach, a hard link gets past no-follow, and a named pipe hangs the reader forever.

Bad:
Anyone who can write to `shared_dir` can make `run.log` a link to a private file, or a pipe that never answers:
```python
log_text = (shared_dir / "run.log").read_text()
```

Good:
A symlink makes the open itself fail; the `fstat` check catches hard links, pipes, and files owned by someone else:
```python
log_fd = os.open(shared_dir / "run.log", os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK)
log_stat = os.fstat(log_fd)
if not stat.S_ISREG(log_stat.st_mode) or log_stat.st_nlink != 1 or log_stat.st_uid != os.getuid():
    os.close(log_fd)
    sys.exit(f"ERROR: {shared_dir}/run.log is a link or special file, or not yours; delete it and rerun")
with os.fdopen(log_fd) as log_file:
    log_text = log_file.read()
```

### CR-I12: No Wildcards In User Searches
A violation is a value from a user placed inside a pattern language, such as a search term in SQL `LIKE`, a filename in a glob, or text in a regex, where its wildcards still act as wildcards. The rule is followed when the code uses a plain substring or equality match instead, such as SQLite's `instr`, or escapes the value with the library's own function, such as `re.escape` or `glob.escape`. Code that puts no user values into patterns follows the rule. Why: a search for `run_1` also matches `run11`, and a search for `%` matches every row.

Bad:
Searching for `run_1` also matches `run11` and `run21`:
```python
db.execute("SELECT name FROM reports WHERE name LIKE ?", (f"%{search}%",))
```

Good:
```python
db.execute("SELECT name FROM reports WHERE instr(name, ?) > 0", (search,))
```

### CR-I13: Make Control Characters Visible Before Printing
A violation is printing text the code did not write, such as tool output, log lines, file names, commit messages, or chat text, to a terminal or TUI with its control characters intact. The rule is followed when the code decodes the text and replaces every control character except newline and tab with a visible form before printing. Code that prints only its own fixed strings follows the rule. Why: one unterminated sequence in that text can freeze the screen, change the window title, write the clipboard, or overwrite earlier output to fake a result.

Test the fix with each of these sequences:
- `\x1b]` (OSC) with no `\x07` or `\x1b\\` terminator: swallows all text after it. `\x1b]0;` and `\x1b]2;` set the window title, `\x1b]52;` writes the clipboard, and `\x1b]8;` makes a link whose target differs from its text.
- `\x1b(0` (DEC line-drawing charset) with no `\x1b(B`: every later lowercase letter prints as a box-drawing glyph.
- `\x1b[200~` and `\x1b[201~` (bracketed-paste markers): a TUI that reads this output as input treats everything after `200~` as pasted text, and a `201~` inside a paste ends it early so the rest runs as typed keys.
- `\x1b[2J`, `\x1b[H`, `\x1b[<n>A`, and a bare `\r`: clear the screen or move the cursor, so later text overwrites earlier output.
- `\x1bc` (full reset) and `\x1b[?1049h` (alternate screen): wipe or hide the user's scrollback.
- `\x9b` and `\x9d` (8-bit CSI and OSC, code points U+009B and U+009D): some terminals act on them with no `\x1b` at all.

Bad:
A job log containing `\x1b]0;` with no terminator swallows every line printed after it:
```python
print(result.stdout.decode())
```

Good:
```python
# C0 controls except tab and newline, DEL, and C1, which some terminals read as CSI and OSC.
UNSAFE_CONTROL = re.compile(r"[\x00-\x08\x0b-\x1f\x7f-\x9f]")

text = result.stdout.decode(errors="replace")
print(UNSAFE_CONTROL.sub(lambda match: f"\\x{ord(match.group()):02x}", text))
```

### CR-I14: Empty Secrets Never Match
A violation is a secret check, such as a shared token compared with `hmac.compare_digest`, that passes when both the configured secret and the one sent are empty. The rule is followed when an empty configured secret turns the feature off with its own error, and a test sets the secret empty, sends an empty value, and expects a refusal. Why: a constant-time compare of two empty strings is a match, so the "no secret set" check is the only thing keeping an unconfigured server open, and nothing notices if it is dropped.

Bad:
```python
if not hmac.compare_digest(sent_token, config.join_token):
    abort(403, "join token is wrong")
```

Good:
```python
if config.join_token == "":
    abort(403, "joining is off: join_token is empty in the server config")
if not hmac.compare_digest(sent_token, config.join_token):
    abort(403, "join token is wrong")
```

### CR-I15: Line-Based Formats Refuse Control Characters
A violation is a value from outside the program, such as a username or host name, written into text that is later read back line by line, such as a log, an HTTP header, or a `key: value` file, without refusing newlines and other control characters. The rule is followed when the value is refused at entry if it holds a control character, and the code that reads the lines back refuses a repeated key instead of letting the last one win. Why: a newline in the value starts a line of its own, and whoever reads the lines back acts on a forged entry.

Bad:
A username of `bob\nlogin ok user=admin` adds a second, forged log line:
```python
log_file.write(f"login ok user={username}\n")
```

Good:
```python
if not username.isprintable():
    raise ValueError(f"username {username!r} holds a control character such as a newline; send the bare name")
log_file.write(f"login ok user={username}\n")
```

### CR-I16: Open Calls That Create Visible Content Need A Gate
A violation is a call anyone can make without credentials, such as a request for an account, that creates something other people see, such as an entry in a review queue, and is protected only by a global cap on how many may wait. The rule is followed when the call needs a secret that only real callers hold, such as the sign-up token the server already uses, or the cap counts per caller. Why: one stranger fills the global cap and every real caller is refused, while the entries they create pile up for the people who have to clear them.

Bad:
```python
@route("POST /account-requests")
def request_account(body):
    if count_pending_requests() >= MAX_PENDING_REQUESTS:
        abort(429, "too many requests are pending")
    add_to_review_queue(body["username"])
```

Good:
```python
@route("POST /account-requests")
def request_account(body):
    check_signup_token(body.get("signup_token"))
    if count_pending_requests() >= MAX_PENDING_REQUESTS:
        abort(429, "too many requests are pending")
    add_to_review_queue(body["username"])
```

### CR-I17: Check Input The Way Its Consumer Reads It
A violation is a check on text that a later step or another program will decode or parse, such as a path, URL, identifier, config file, permission subject, or source code, that matches less than that consumer accepts. That includes a check on the raw string when the consumer decodes percent escapes, backslashes, or path parts first, and a check that misses a spelling the consumer accepts: another separator, another case, a quoted form, several statements on one line, a comment or string, or a wildcard where the check compares a prefix. The rule is followed when the check decodes and parses the input the way the consumer will, with the consumer's own parser or documented grammar, such as Python's `tokenize` or `ast` or a TOML library for source and config, or refuses any input that holds an escape, and a test feeds it every equivalent spelling of what it guards against. Input that no later step decodes or parses follows the rule. Why: a check that `/api/v1/items%2f..%2fadmin` has no `..` part passes, and a server that decodes `%2f` before routing then sends the request to `/api/v1/admin`; a guard that misses one spelling looks in place while it does nothing.

Bad:
```python
def has_dot_part(path):
    return ".." in path.split("/")
```

Good:
```python
from urllib.parse import unquote

def has_dot_part(raw_path):
    decoded = unquote(raw_path)
    return any(part in {".", ".."} for part in decoded.split("/"))
```

### CR-I18: One Escaper Per Context
A violation is more than one helper that escapes text for the same context (HTML, an HTML attribute, a shell word) in one codebase, or an HTML escaper that leaves `'` alone. The rule is followed when every place that puts text into that context calls one shared escaper, and for HTML that escaper covers `&`, `<`, `>`, `"`, and `'`. Code that escapes nothing follows the rule. Why: with a four-character escaper and a five-character one in the same codebase, the page is safe only until someone uses the short one inside a single-quoted attribute.

Bad:
```python
def escape_html(text):
    return str(text).replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;").replace('"', "&quot;")

link = f"<a title='{escape_html(name)}'>"
```

Good:
```python
import html

link = f"<a title='{html.escape(name)}'>"
```

### CR-I19: Strip Environment Namespaces By Prefix
A violation is code that cleans a child process's environment by deleting a fixed list of names from a dangerous group of variables, such as `GIT_*` or `LD_*`, and passes the rest of the environment on. The rule is followed when the code builds the environment from an allowlist of safe variables, or removes every variable with the prefix (`GIT_`, `LD_`, `DYLD_`) and then adds back the ones it needs. Code that does not clean a child's environment follows the rule. Why: removing `GIT_DIR` and `GIT_WORK_TREE` by name leaves `GIT_SSH_COMMAND`, `GIT_ASKPASS`, and `GIT_CONFIG_COUNT` set, and each one lets whoever set it run a command or change the config of the child `git`.

Bad:
```python
git_env = dict(os.environ)
for name in ("GIT_DIR", "GIT_WORK_TREE", "GIT_INDEX_FILE"):
    git_env.pop(name, None)
subprocess.run(["git", "status"], env=git_env, check=True)
```

Good:
```python
git_env = {
    name: value
    for name, value in os.environ.items()
    if not name.startswith(("GIT_", "LD_", "DYLD_"))
}
subprocess.run(["git", "status"], env=git_env, check=True)
```

### CR-I20: Refuse Non-Finite Numbers
A violation is a number parsed from outside the program that is stored or compared without refusing `NaN`, `inf`, and `-inf`, or without an upper limit. The rule is followed when the code refuses non-finite values and values outside a stated range before the number reaches storage. Input that can only be an integer follows the rule. Why: `inf` passes a "not negative" check. A strict JSON encoder then refuses to write it, so every later save of that store fails, and a lenient one writes `Infinity`, which other JSON parsers refuse to read.

Bad:
```python
spend_usd = float(body["spend_usd"])
if spend_usd < 0:
    raise BadRequest("spend_usd must not be negative")
```

Good:
```python
spend_usd = float(body["spend_usd"])
if not math.isfinite(spend_usd) or not 0 <= spend_usd <= MAX_SPEND_USD:
    raise BadRequest(f"spend_usd must be between 0 and {MAX_SPEND_USD}, got {body['spend_usd']!r}")
```

### CR-I21: Verify A File Against Something It Didn't Bring
A violation is code that trusts a downloaded, cached, or restored file because of a checksum, signature, or key that came from the same place as the file, or because the file is encrypted. The rule is followed when the expected digest or public key is pinned where the file's source can't change it, such as the repo or the installed client, and the check runs before the file is used, moved into place, or allowed to delete anything. Encrypting to a public key proves nothing about who made the file; a signature does. Why: whoever can replace the file can replace a checksum or key that travels with it, so the check passes for exactly the attacker it exists to stop.

Bad:
Whoever can replace the tarball on the mirror can replace the `.sha256` file next to it:
```python
tarball = download(f"{MIRROR}/tool-1.4.tar.gz")
expected = download(f"{MIRROR}/tool-1.4.tar.gz.sha256").decode().split()[0]
if hashlib.sha256(tarball).hexdigest() != expected:
    sys.exit("ERROR: tool-1.4.tar.gz does not match its checksum; delete it and download again")
```

Good:
```python
# From the upstream release page for tool 1.4.
TOOL_SHA256 = "<SHA256_FROM_RELEASE_PAGE>"

tarball = download(f"{MIRROR}/tool-1.4.tar.gz")
if hashlib.sha256(tarball).hexdigest() != TOOL_SHA256:
    sys.exit("ERROR: tool-1.4.tar.gz does not match the pinned checksum; the mirror copy may be tampered with")
```

### CR-I22: Allow Known Good, Don't Block Known Bad
A violation is a check meant to keep a value inside a set of good values that instead refuses a list of bad ones, such as rejecting URLs that contain one public host when only internal mirrors are allowed. The rule is followed when the check names what is allowed, such as an exact list of hosts, refuses everything else, and compares in the form the consumer will use, such as the parsed, lowercased host (CR-I17). CR-I19 applies this to a child's environment. Why: a list of bad values is never complete, and every spelling it misses, such as another case or another host, goes straight through.

Bad:
`https://GitHub.com/...` and every other public host get through:
```python
def is_allowed(url):
    return "github.com" not in url
```

Good:
```python
ALLOWED_HOSTS = {"mirror.example.org"}

def is_allowed(url):
    return (urlsplit(url).hostname or "") in ALLOWED_HOSTS
```

### CR-I23: Name Refs In Full When A Check Depends On Them
A violation is a check that resolves a short ref name, such as `origin/main` or `main`, when a branch, tag, or replace ref with that name could exist, or that passes when the ref or the merge base can't be found. The rule is followed when the check uses the full ref (`refs/remotes/origin/main`), sets `GIT_NO_REPLACE_OBJECTS=1`, and fails with a message when the ref or the merge base is missing. Why: git resolves a short name through several namespaces in order, so anyone who can create a branch can choose what the check compares against.

Bad:
After `git branch origin/main HEAD`, git resolves `origin/main` to the local branch, and the gate sees no changed files:
```bash
merge_base="$(git merge-base origin/main HEAD)"
git diff --name-only "$merge_base" HEAD
```

Good:
```bash
export GIT_NO_REPLACE_OBJECTS=1
if ! merge_base="$(git merge-base refs/remotes/origin/main HEAD)"; then
    echo "ERROR: no merge base with refs/remotes/origin/main; run git fetch origin main and retry" >&2
    exit 1
fi
git diff --name-only "$merge_base" HEAD
```

### CR-I24: Send A Credential Only To The Host That Reads It
A violation is code that attaches a token, password, or signed header to a request because the host passes a fetch allowlist, such as any host under an internal domain, when only one service reads that credential. The rule is followed when the credential is added only when the parsed, lowercased host equals the one service that issued it, such as the CI server for a CI job token, no credential is sent when that host is unknown, and a test shows another allowed host gets the request without the credential. Code that sends no credentials follows the rule. Why: every other host on the allowlist gets a working credential, and the one that leaks it is usually a box nobody thought of as part of the check.

Bad:
Every internal host, including a mirror anyone can run a server on, gets the CI job token:
```python
def request_headers(url):
    host = urlsplit(url).hostname or ""
    if host.endswith(".corp.example.org"):
        return {"JOB-TOKEN": os.environ["CI_JOB_TOKEN"]}
    return {}
```

Good:
```python
CI_SERVER_HOST = urlsplit(os.environ["CI_SERVER_URL"]).hostname

def request_headers(url):
    if urlsplit(url).hostname == CI_SERVER_HOST:
        return {"JOB-TOKEN": os.environ["CI_JOB_TOKEN"]}
    return {}
```

### CR-I25: A Permission On A Request's Name Can't Limit What Its Body Asks For
A violation is a limit enforced by allowing or denying request names, such as message subjects, URL paths, or RPC method names, when a field in the request body can change what the request does, such as a durable flag, a replica count, or a target id. The rule is followed when the caller is denied the request altogether and a trusted service makes it, or when the server checks the body field itself, and a test sends the allowed name with the forbidden body and expects a refusal. Code with no name-based permissions follows the rule. Why: denying the name a client usually uses leaves the same effect one body field away, and the permission list still reads as if the limit holds.

Bad:
`consumer.create` with `{"durable": true}` makes the same durable consumer, and it is allowed:
```python
DENIED_SUBJECTS = {"consumer.create_durable"}

def is_allowed(subject, body):
    return subject not in DENIED_SUBJECTS
```

Good:
```python
CREATE_SUBJECTS = {"consumer.create", "consumer.create_durable"}

def is_allowed(subject, body):
    if subject in CREATE_SUBJECTS:
        return not body.get("durable")
    return True
```

### CR-I26: Identity Calls Are Tested On Every Kind Of Handle
A violation is code that takes an identity from an operating system or library call, such as a peer uid from a socket option, a client certificate's subject, or a token's subject, and trusts it because the call returned success, with tests only on a handle that has an identity. The rule is followed when the code checks that the answer is a credential before reading a field from it, such as the exact length the kernel wrote, a version field, a value no account has, or that the socket is connected and not listening, and a test feeds each other kind of handle it can be given and expects an error: a file, a socket of another family, an unconnected socket, a listening socket. Why: these calls often succeed on handles outside their contract and fill the answer with something else, such as uid 0, uid -1, or the caller's own uid, so code that checks only the return code turns a wrong handle into a forged identity.

Bad:
On Linux this returns -1 for a TCP, UDP, or unconnected socket, and the server's own uid for a listening socket:
```python
def peer_uid(sock):
    creds = sock.getsockopt(socket.SOL_SOCKET, socket.SO_PEERCRED, struct.calcsize("3i"))
    _pid, uid, _gid = struct.unpack("3i", creds)
    return uid
```

Good:
```python
def peer_uid(sock):
    if sock.family != socket.AF_UNIX or sock.type != socket.SOCK_STREAM:
        raise ValueError(f"peer_uid needs an AF_UNIX stream socket, got {sock.family!r} {sock.type!r}")
    # A listening or unconnected socket raises here; a listener would otherwise report its own uid.
    sock.getpeername()
    creds = sock.getsockopt(socket.SOL_SOCKET, socket.SO_PEERCRED, struct.calcsize("3i"))
    pid, uid, _gid = struct.unpack("3i", creds)
    if pid <= 0 or uid < 0:
        raise ValueError(f"peer_uid: the socket has no peer credentials (pid {pid}, uid {uid})")
    return uid
```

### CR-I27: Check Every Directory Above A File That Grants Access
A violation is code that reads a file that decides access or identity, such as a public key, an allow list, or a binding of one identity to another, and checks the owner and mode of the file and at most its immediate directory. The rule is followed when every directory from `/` down to the file is checked without following links, each owned by root or the reader and not writable by group or other unless it is root-owned and sticky, the path is absolute with no `..`, and the file is then read from the same handle that was checked (CR-I11). Code that reads no such file follows the rule. Why: whoever can write any directory on the way can rename the next one aside and put their own file in its place, which forges access as surely as writing the file itself.

Tests of the walk own every directory they check. The rule for one directory is a function of plain values (owner, mode, the trusted owners) tested with made-up values, and the walk is tested under a root whose ancestors are known, such as `/tmp` after the test checks it is root-owned and sticky, never under `$TMPDIR` or the current directory. Why: a walk over every ancestor makes the host's whole directory tree part of the test's input, so the test passes on one machine and fails on another.

Bad:
Anyone who can write `shared/` can move `keys/` aside and put their own `key.pub` in its place, and this still accepts it:
```python
def check_key_file(key_file):
    for path in (key_file, key_file.parent):
        info = path.stat()
        if info.st_uid not in TRUSTED_OWNERS or info.st_mode & 0o022:
            raise PermissionError(f"{path} must be owned by you or root and not writable by others")
```

Good:
```python
def check_key_file(key_file):
    if not key_file.is_absolute() or ".." in key_file.parts:
        raise PermissionError(f"{key_file} must be an absolute path with no '..'")
    for path in (*reversed(key_file.parents), key_file):
        info = os.lstat(path)
        sticky_root_dir = info.st_uid == 0 and info.st_mode & stat.S_ISVTX
        writable_by_others = info.st_mode & 0o022 and not sticky_root_dir
        if stat.S_ISLNK(info.st_mode) or info.st_uid not in TRUSTED_OWNERS or writable_by_others:
            raise PermissionError(f"{path} must be a real directory owned by you or root and not writable by others")
```

### CR-I28: An Exception To A Security Check Is Reviewed By Someone Else
A violation is an exception to a security check, such as an allow-list entry for a known vulnerability, a suppressed scanner finding, or a skipped audit, that names the person who added it as its reviewer, or that has no reviewer or no expiry date. The rule is followed when the entry names a reviewer other than its author, states why the finding can't be fixed now, and carries a date after which the check fails again. Why: an exception approved by the person who needed it is the check switched off with a note attached, and with no expiry date it stays switched off after the fix becomes available.

Bad:
The author approved their own waiver, and it never expires:
```toml
[[waiver]]
id = "<ADVISORY_ID>"
reason = "not reachable"
author = "alice"
reviewer = "alice"
```

Good:
```toml
[[waiver]]
id = "<ADVISORY_ID>"
reason = "the vulnerable parser is never called; the fixed release needs the 2.x API, tracked in <ISSUE>"
author = "alice"
reviewer = "bob"
expires = "2027-02-28"
```

### CR-I29: Check A Path Is Inside Its Directory Before Changing What It Names
A violation is code that deletes, moves, or overwrites a path taken from user input without first resolving it and checking it lies under the directory it is meant for. The rule is followed when the resolved path is checked against that root before the operation. Why: one `..` or symlink deletes the data the command exists to protect.

Bad:
```python
def remove_run(name):
    shutil.rmtree(RUNS_DIR / name)
```

Good:
```python
def remove_run(name):
    target = (RUNS_DIR / name).resolve()
    if not target.is_relative_to(RUNS_DIR.resolve()) or target == RUNS_DIR.resolve():
        sys.exit(f"ERROR: {name!r} is not a run under {RUNS_DIR}; pass a run name from 'runs list'")
    shutil.rmtree(target)
```

### CR-I30: A Generated Name Uses A Separator Its Parts Can't Contain
A violation is a generated name that joins a user-supplied part to other fields with a separator that part may contain, and is later matched by prefix or split. The rule is followed when the separator is a character the part can't contain. Why: one user's prefix matches another's name, so the code acts on the wrong user's data.

Bad:
A prefix match for user `alice` also finds every run of user `alice-1`:
```python
key = f"{user}-{run_id}"
mine = [name for name in store if name.startswith(f"{user}-")]
```

Good:
User names can't contain `/`:
```python
key = f"{user}/{run_id}"
mine = [name for name in store if name.split("/", 1)[0] == user]
```

## CR-J: Files

### CR-J1: Prose Extensions
A violation is a prose file given a custom extension, such as `.prompt`, instead of `.md`. The rule is followed when prose files end in `.md`. Code that creates or names no prose files follows the rule.

### CR-J2: XDG Locations
A violation is a config, cache, or runtime path hardcoded under the home directory, such as `~/.config/tool`, instead of using `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, or `XDG_RUNTIME_DIR` with the fallback stated next to it. The rule is followed when such paths come from the XDG variable. Code with no config, cache, or runtime files follows the rule.

Bad:
```python
config_yaml = Path.home() / ".config" / "tool" / "config.yaml"
```

Good:
```python
config_home = Path(os.environ.get("XDG_CONFIG_HOME", Path.home() / ".config"))
config_yaml = config_home / "tool" / "config.yaml"
```

### CR-J3: Private Temp Files
A violation is writing to a fixed path under `/tmp`, such as `/tmp/output.txt`, instead of a path created by `mktemp` or `tempfile`, or removing a temp file on the last line instead of in an exit trap or context manager. The rule is followed when temp files are private and cleaned up when the process exits, and cleanup removes only the paths this run created, by exact path, never by a glob in a shared directory. Code with no temp files follows the rule. Why: a predictable name on a shared machine collides with another user's run, and a glob such as `rm -rf /tmp/tmp.*` deletes other users' and other sessions' temp dirs.

Bad:
```python
temp_dir = Path("/tmp/build-report")
temp_dir.mkdir(exist_ok=True)
...
shutil.rmtree(temp_dir)
```

Good:
```python
with tempfile.TemporaryDirectory() as temp_dir:
    ...
```

### CR-J4: Resolve Symlinks
A violation is writing to, or reporting the location of, a caller-supplied path without resolving symlinks first with `realpath`, `.resolve()`, or `File.realpath`. The rule is followed when such paths are resolved before use. Code that writes to and reports no caller-supplied paths follows the rule.

Bad:
```python
print(f"writing report to {report_dir}")
```

Good:
```python
print(f"writing report to {report_dir.resolve()}")
```

### CR-J5: Self Locating Scripts
A violation is a script that reads or runs files by a relative path, such as `./settings.ini`, `data/input.csv`, or `make -C .`, without first changing to its own directory with a `SCRIPT_DIR` line and `cd "$SCRIPT_DIR"`. The rule is followed when such scripts locate themselves first (see BASH.md, New Scripts). Scripts that use no relative paths follow the rule.

Bad:
```bash
make -C . release
```

Good:
```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
cd "$SCRIPT_DIR"
make release
```

### CR-J6: Ids That Name Files Are Never Reused
A violation is a file or cache entry named after a row id from a table that can hand a deleted row's id to a new row, such as an SQLite `INTEGER PRIMARY KEY` without `AUTOINCREMENT`. The rule is followed when those ids are never reused, or the name also includes something unique such as a content hash; code that names no files after row ids follows the rule. Why: after a delete, the next insert can get the same id, and cleaning up the old row's file deletes the new row's file.

Bad:
Delete the newest upload and the next one gets its id, so cleaning up the old file can remove the new one:
```sql
CREATE TABLE uploads (id INTEGER PRIMARY KEY, filename TEXT NOT NULL);
-- each file is stored at uploads/<id>
```

Good:
```sql
CREATE TABLE uploads (id INTEGER PRIMARY KEY AUTOINCREMENT, filename TEXT NOT NULL);
-- each file is stored at uploads/<id>
```

### CR-J7: Name A File For Its Purpose
A violation is a file named after how it works instead of what it is for, such as `curl-loop.sh` for a script that waits until a deploy finishes. The rule is followed when someone who has never opened the file can tell from its name why they would run or read it. A file that holds several jobs is split by job, each part named for its own job, not renamed to something broad enough to cover them all. Changes that add or rename no files follow the rule. Why: the mechanism is the part most likely to change, and a listing of mechanism names makes the reader open every file to find the one they need.

Bad:
```text
scripts/curl-loop.sh
scripts/parse.py
```

Good:
```text
scripts/wait-for-deploy.sh
scripts/extract-build-errors.py
```

### CR-J8: Replace Files By Rename
A violation is code that overwrites a file other code reads, such as a config, a state file, or a published report, by writing to the final name directly. The rule is followed when the content goes to a new temp file in the same directory, is renamed over the final name, and the temp file is removed if anything fails first. When the file is a program or config that a running service loads, the previous copy is kept until the new one has started and stayed up, so a version that crashes at start can be put back. Code that writes no files others read follows the rule. Why: a crash or a full disk halfway leaves half a file under the real name, and a reader that opens it mid-write sees a partial file.

Bad:
```python
state_file.write_text(json.dumps(state))
```

Good:
```python
temp_fd, temp_name = tempfile.mkstemp(dir=state_file.parent)
try:
    # mkstemp creates the file 0600; as of 2026-10-21 other users read this file, so 0644 keeps it readable to them.
    os.fchmod(temp_fd, 0o644)
    with os.fdopen(temp_fd, "w") as temp_file:
        json.dump(state, temp_file)
    os.replace(temp_name, state_file)
finally:
    # After a successful replace the temp name is gone, so this only cleans up a failed write.
    Path(temp_name).unlink(missing_ok=True)
```

### CR-J9: Each Run Owns Its Scratch Dir
A violation is a program that deletes and reuses a fixed work dir, such as `cache/replay/`, while another run of the same program can be using it. The rule is followed when each run makes its own dir with a unique name, such as `mkdtemp`, and deletes only that dir. Why: one run deletes files another run is still reading, and the second run fails with an error that looks like a bug in its input.

Bad:
A second run starts and wipes the dir the first run is still using:
```python
replay_dir = cache_dir / "replay"
shutil.rmtree(replay_dir, ignore_errors=True)
replay_dir.mkdir()
```

Good:
```python
replay_dir = Path(tempfile.mkdtemp(prefix="replay-", dir=cache_dir))
try:
    run_replay(replay_dir)
finally:
    shutil.rmtree(replay_dir)
```
