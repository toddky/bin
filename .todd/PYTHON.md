# Python Coding Guidelines

Style rules for all Python code. The cross-language rules (naming basics, control flow, string building, error-message content, comment style, safety, paths) live in CODE_REVIEW.md and are not repeated here.

## Naming

- No abbreviated locals. Use `output` not `out`, `last_line` not `last`, `message` not `msg` in new code.
- End a path variable in `_file`, `_dir`, or the extension (`_md`, `_txt`, `_json`): `url_file`, `runtime_dir`, `readme_md`, `config_txt`. Not `url_path` or bare `url` (CR-C4).
- Use the `num_` prefix for integer counts: `num_passes`, `num_failures`, `num_signatures`. Not `<thing>_count` or `<thing>s_seen`.
- API field names (server / CSV / JSON keys) keep their original spelling even if they look abbreviated: `jobid`, `sigid`, `sourcecode`. One grep then finds the field in server and client code.
- Name generic helpers after the binary or concept they wrap: a tmux pass-through is `tmux(...)`, not `run_tmux(...)` or `tmux_cmd(...)`.
- For a parsed command line, name the head `command` and the tail `args` (the list of arguments after the command). Not `first`, `first_token`, `head`, or `cmd`.

  ```python
  command, *args = shlex.split(line)
  ```

- Prefer `word` / `words` over `token` / `tokens` for shell-split results. Reserve "token" for typed lexer output, not whitespace-split strings.

## Arguments

- Use argparse instead of manual sys.argv handling.
- Prefer system APIs (e.g. `pwd` module) over environment variables where available.
- One `parser.add_argument(...)` call per line. Do not wrap a single call across multiple lines.

## Shell Strings

- Use `shlex.split` to tokenize a shell command line. `str.split` and `str.split(maxsplit=N)` mangle quoted arguments and paths with spaces. Whenever you `shlex.split`, rebuild with `shlex.join`, never `' '.join(...)` or character-offset slicing of the original string. The split/join pair is symmetric and re-quotes anything that needs it.

  ```python
  words = shlex.split(line)
  command = words[0]
  args = words[1:]
  return shlex.join([replacement] + args)
  ```

  Not:

  ```python
  return replacement + line[len(command):]
  ```

## Regexes

`$` also matches just before a trailing newline, so `^name$` accepts `"nightly\n"`. To check that a whole string matches, use `re.fullmatch`.

```python
if not re.fullmatch(r"[a-z0-9_-]+", run_name):
    sys.exit(f"ERROR: run name {run_name!r} must be lowercase letters, digits, _ or -")
```

Not:

```python
if not re.match(r"^[a-z0-9_-]+$", run_name):
    sys.exit(f"ERROR: run name {run_name!r} must be lowercase letters, digits, _ or -")
```

## Control Flow

- Use explicit `return` statements in helpers. Multiple `return None, False` / `return output, True` paths are preferred over a single trailing expression.
- Compute a value that doesn't change between iterations once, above the loop (CR-B3):

  ```python
  messages = result.get('messages') or []
  for message in messages:
      ...
  ```

  Not:

  ```python
  for message in (result.get('messages') or []):
      ...
  ```

- Hoist nested chains into named locals before they're used. Write:

  ```python
  blocks = message.get('blocks') or []
  text = (blocks[0].get('text', {}).get('text') or '') if blocks else ''
  lines = text.splitlines()
  first_line = lines[0].strip() if lines else ''
  ```

  Not:

  ```python
  first_line = ((message.get('blocks') or [{}])[0].get('text', {}).get('text') or '').splitlines()[0].strip()
  ```

## Lists Over Concatenation

When building a string from multiple parts (query params, command flags, CSV fields, etc.), collect the parts in a list and join. Do not concatenate with `\` line continuations or `+`.

```python
params = []
params.append(f"target_branch={target_encoded}")
params.append('state=all')
params.append('per_page=100')
params.append(f"page={page}")
endpoint = f"projects/{PROJECT_ID}/merge_requests?{'&'.join(params)}"

flags = []
flags.append('-v')
flags.extend(['-u', username])
flags.extend(['--timeout', str(timeout)])
result = run(' '.join(flags))
```

Not:

```python
endpoint = (f"projects/{PROJECT_ID}/merge_requests"
            f"?target_branch={target_encoded}"
            f"&state=all")
```

## Defensive Defaults

Apply defaults and conversions at the lookup site, not deferred to a later guard clause.

- `or []` immediately after a dict lookup that may be `None` and is about to be iterated.
- `or ''` immediately after a lookup so subsequent string methods don't blow up on `None`.
- Drop fallbacks when the caller guarantees the value. Use `os.environ['XDG_RUNTIME_DIR']` with no default; let it raise.
- Default and convert at each level that can be `None`, not once at the end.

## Paths and Environment

- Use `Path` from `pathlib` for all filesystem paths instead of `os.path`.

## Subprocess

- Prefer `subprocess.run(..., check=True)` and catch `CalledProcessError`. Only inspect `returncode` manually when you need to branch on it (e.g. forwarding a child's exit code to the caller).
- Always pass `text=True` (or `encoding=...`) when capturing output. Don't work with bytes by default.

## Safety

- Never expose secrets (API tokens, passwords, etc.) in command arguments; they are visible in `ps -ef`. Use environment variables, `stdin`, or config files instead.
- Never write directly to `/tmp`. Use `tempfile.mkdtemp()` or `tempfile.NamedTemporaryFile()` and clean up with a `try/finally` or context manager.
- Before `urllib.request.urlopen`, check that the URL's scheme is `http` or `https`; `urlopen` also opens `file://` and other schemes.

## Docstring Examples and Names

- Every function gets a docstring with a concrete input -> output example:

  ```python
  def names_in_k_expression(expression):
      """"tsc_access_sanity or data_mover_basic" -> ["tsc_access_sanity", "data_mover_basic"]"""
  ```

- Names say what the thing does: `check_smoke_results.py` with `read_outcomes`, not `smoke_check.py` with `verdicts`.

## Comments and Section Structure

- Keep comment blocks to max 2 lines. One sentence per line. Write short sentences that fit in 120 columns.
- Comments explain *why*: intent, gotchas, non-obvious reasons. Delete a comment that only narrates the code; don't trim it.
- When code reproduces another tool's behavior, add a one-line comment linking the exact upstream source (file + commit SHA + line).
- Don't delete existing comments unless they're incorrect or no longer relevant. Update them to match new code behavior.
- Start with the standard sections that apply, in this order: `ARGUMENTS`, `ENVIRONMENT`, `HELPERS`.
- Name each later section after its step (`GET MESSAGES`, `SEND MESSAGES`, `POLL`), in reading order. Call a small main section `MAIN`.
- Headers are all caps and no more than three words (CR-B9).
- Each header is a `#` followed by a space and 78 `=` characters, then the title line, then another `#` and 78 `=` characters:

  ```
  # ==============================================================================
  # ENVIRONMENT
  # ==============================================================================
  ```
