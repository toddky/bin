# Markdown

Rules for writing a Markdown file: its headings, lists, code, and source citations.
`HUMAN.md` covers the wording, and `DOCUMENT.md` covers how a document is organized. For a reply in a chat, `CLAUDE.md` sets the heading level.

| Section | Covers |
|---|---|
| MD-A | Headings |
| MD-B | Lists |
| MD-C | Code and sources |

## MD-A: Headings

### MD-A1: Use `#` Headings, Not Underlines
Write a heading as `#`, `##`, or `###` at the start of the line. Don't use the underline style, where a row of `=` or `-` sits under the title. Three things break with underlines:

- Search: `grep '^## '` no longer finds the sections, and neither does a tool that builds an outline from `#` lines.
- Levels: underlines give only two levels, so a file ends up mixing both styles.
- Accidents: a `---` line right under a paragraph turns that paragraph into a heading, when a divider was meant.

An underlined title is easier to spot in plain text, but people and agents search these files more than they scroll them. Source: [1].

Not:

```markdown
Rules For Any Setup
-------------------
```

But:

```markdown
## Rules For Any Setup
```

### MD-A2: One Title, No Skipped Levels
Give a file one `#` heading, its title, on the first line. Go down one level at a time: `##` for sections and `###` for the items in a section. A skipped level makes an outline show an item under the wrong section.

## MD-B: Lists

### MD-B1: Numbers Only When The Order Or The Number Matters
Use `-` for a list whose order doesn't matter. Use `1.` when the steps run in order, or when the reader will answer by number. A numbered list tells the reader the order means something.

### MD-B2: One Sub-Bullet Per Instruction Under A Step
Give each instruction under a numbered step its own `-` sub-bullet. Don't write them as indented lines with no marker, because Markdown joins those lines into one paragraph, and a reader skips an instruction in the middle of it. A sentence that only finishes the thought of the bullet above stays in that bullet.

## MD-C: Code And Sources

### MD-C1: Fence Code And Name The Language
Put commands, code, and file contents in a fenced block, and name the language after the opening fence, such as `bash` or `markdown`. Put a command, path, flag, or id inside a sentence in backticks. The reader can then copy it exactly, and nothing in it is read as Markdown.

### MD-C2: Cite Sources By Number
When a file cites outside sources, end the claim with `Source: [n].`, or put `[n]` after the claim inside a sentence. List the sources in a `## References` section at the end, numbered in the order they first appear. Give each one its author, a linked title, and a date. Give a source only to a claim that needs one; a rule that is plain sense needs none. Don't put a link in the middle of a rule, because it hides where the rule ends and the evidence begins.

### MD-C3: No Raw HTML
Write plain Markdown, with no HTML tags. Chat tools, terminals, and some renderers show the tags as text.

## References

1. CommonMark Spec, version 0.31.2, [Setext headings](https://spec.commonmark.org/0.31.2/#setext-headings).
