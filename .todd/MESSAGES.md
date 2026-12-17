# Writing Messages

Rules for text sent to people: Slack, email, MR and PR comments and descriptions, Jira comments and descriptions, and commit messages.

`HUMAN.md` applies too. These rules sit on top of it and hold only for messages, whose reader already knows the subject and wants the point. A document's reader arrives cold (`DOCUMENT.md`), and a slide wants a table (`PRESENTATION.md`).

| Section | Covers |
|---|---|
| MSG-A | Structure |
| MSG-B | What to leave out |
| MSG-C | Mentions |
| MSG-D | Evidence |

## MSG-A: Structure

### MSG-A1: Lead With The Point
Lead with the finding or the ask. One sentence of context is usually enough.

### MSG-A2: Prose Over Lists
No bullet lists for things that read naturally as prose. A bullet list is fine for short, parallel items the reader scans or looks up, such as the kinds of thing HM-E5 says to link. Use a numbered list only for genuinely enumerable steps.

### MSG-A3: No Bold Headers
No bold section headers like `**Root cause:**` or `**Summary:**`. Just write the sentence.

### MSG-A4: Name The Subject
Don't open a new message or thread with "it" or a bare "this". Not "This is failing again", but "The nightly build is failing again". "This" followed by a noun is fine: "This MR fixes the upload timeout". A reply can open with "it" only when the message it answers names exactly one thing.

## MSG-B: What to leave out

### MSG-B1: Skip Known Context
Don't restate context the reader already knows, like their own commit or their own rename. If you @-mention someone, don't also write their name in a commit citation.

### MSG-B2: No Unasked Explanation
Don't explain how things work unless asked, and don't add caveats or background the person didn't ask about.

## MSG-C: Mentions

### MSG-C1: Recipient First
Put the primary recipient at the top of the message: `@username your question here`.

### MSG-C2: Secondary At The Bottom
Secondary recipients go at the bottom on their own line as `cc @username`. Never `@username FYI` or `@username cc`.

### MSG-C3: First Names In Prose
Slack renders `@` mentions with the user's full display name, and you can't shorten it to a first name inside a real mention. In prose that isn't a mention, use the first name only.

## MSG-D: Evidence

### MSG-D1: Cite The Source Of Each Claim
In an MR, PR or Jira description, each factual claim names where a reader can check it: a file and line, a log or CI job, a doc page, or the command that shows it. Mark a claim you couldn't check as unverified, or leave it out.
