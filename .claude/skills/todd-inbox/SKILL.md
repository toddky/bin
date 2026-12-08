---
name: todd-inbox
description: Use when asked to read, summarize, triage, or DM a digest of the todd-inbox Slack channel, or when the user says "/todd-inbox", "check my inbox channel", or "what's in my inbox".
---

# todd-inbox

`#todd-inbox` is a private Slack channel where Todd drops links and notes to himself: to-dos, things to bookmark, and reading for skill updates. This skill reads it and sends him a compact digest as a self-DM he can scan in a few seconds.

Load `slack-basics` first for Slack tool names, parameter names, and formatting rules.

## Steps

1. Find the channel ID with `slack_search_channels`, query `todd-inbox`, `channel_types: "public_channel,private_channel"`. The channel is private, so the default public-only search returns nothing. Take the workspace host from the returned permalink.
2. Read the whole channel with `slack_read_channel`, following `next_cursor` until there are no more pages. Skip join and other system messages.
3. Group the messages into items (rules below) and build the digest.
4. Send it to Todd's own user ID with `slack_send_message`. The ID is in the Slack tool descriptions as "Current logged in user's user_id". Do not ask before sending, because a self-DM needs no confirmation.
5. Reply to Todd with the message link and nothing else worth reading.

## Grouping

- One top-level bullet per actionable message: a to-do, a "bookmark these" list, a forwarded thread to act on.
- When several actionable messages are about the same project, merge them into one top-level bullet named after the project, with one sub-bullet per message linking to it. This holds even when one of them is a skill update, because Todd scans by project.
- Put every message whose ask is skill updates or reading ("update skills", "review for anything useful", a bare article or repo link) under ONE top-level bullet named `Skill Updates and Reference Reviews`, with one sub-bullet per message. These are all the same kind of task and Todd works through them together.
- When one message carries several links (decks, trackers), make the links sub-bullets of that message's bullet.
- When a later message adds another bookmark, add it as a sub-bullet of the existing 📌 bullet, linked straight to the page, not to the inbox message.

## Linking

- Link the top-level label of an actionable item to its inbox message, so Todd can open the original context: `https://<workspace host>/archives/<channel_id>/p<ts with the dot removed>`.
- In `Skill Updates and Reference Reviews`, link each sub-bullet straight to the website and do NOT link the inbox message. Those inbox messages only hold the link, so a second link to them adds noise.
- Put links on short labels: the article or deck title, the repo name, "<sender>'s post". Never paste bare URLs.
- Add a few words of context in parentheses only when the title alone doesn't say what it is.

## Format

- First line is a bold heading, `**<#channel_id> Summary**`, and it is NOT a bullet. Slack renders `<#channel_id>` as a clickable link to the channel; plain `#todd-inbox` text is not clickable.
- Then a blank line, then a `-` bullet per item. Sub-bullets are `  -` (two spaces).
- Start each top-level bullet with exactly one emoji that fits it, e.g. one matching the project name (🍫 for Program Bar), 📌 for bookmarks, 📚 for skill updates and reading.
- Mark a finished item by putting ✅ right after its bullet marker (`  - ✅ [label](link): Done, <what was done>`). Keep it in the digest so Todd sees it was cleared. Don't use `~text~`, because strikethrough does not render in these messages.
- Use `**text**` for bold. A single `*` renders italic in the message body.
- One line per bullet. No intro, no closing summary, no footer.

## Example

```markdown
**<#channel_id> Summary**

- 🥋 Program Foo:
  - [Push changes and publish results](https://<workspace host>/archives/<channel_id>/p<ts>) ([forwarded post](<url>))
  - [Add links to the Foo skill references](https://<workspace host>/archives/<channel_id>/p<ts>): [repo](<url>), [artifact](<url>)
- 🍫 [Program Bar status update](https://<workspace host>/archives/<channel_id>/p<ts>): Draft and send by Friday
- 📌 [Bookmark Decks and Trackers](https://<workspace host>/archives/<channel_id>/p<ts>):
  - [Team Planning Deck](<url>) (scoping and planning slides)
  - [Program Deck](<url>)
- 📚 Skill Updates and Reference Reviews:
  - [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic)
  - [Agent Skills specification](https://agentskills.io/specification)
  - [Prompt injection](https://en.wikipedia.org/wiki/Prompt_injection) (Wikipedia)
```
