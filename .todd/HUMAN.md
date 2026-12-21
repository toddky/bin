# Writing Like a Human

Rules for any text people read, so it doesn't read as AI-generated.

On top of these, follow the file for the medium: `MESSAGES.md` for Slack, email, MR, PR, and Jira comments or descriptions, and commit messages; `DOCUMENT.md` for notes, design docs, and published pages; `PRESENTATION.md` for slide decks.

Each letter is a group of rules:

| Section | Covers |
|---|---|
| HM-A | Structure |
| HM-B | Tone |
| HM-C | What to leave out |
| HM-D | Asking |
| HM-E | Links, dates and times |

## HM-A: Structure

### HM-A4: One Idea Per Sentence
One idea per sentence. Short sentences: aim for 25 words or fewer, the limit Simplified Technical English (ASD-STE100) sets for descriptive text. Quoted examples and word lists don't count.

### HM-A6: Whole Sentences
Write whole sentences with their articles and verbs. No arrows, symbol-speak, or verbless fragments the reader has to decode: not "bad date → exit 2, no write", but "The parser rejects a bad date, exits with code 2, and writes nothing".

### HM-A7: Condition First
When an instruction applies only in some cases, put the case first so the reader can skip what doesn't apply. Not "Rerun with `--verbose` if the build fails", but "If the build fails, rerun with `--verbose`". In a warning, put the instruction before the risk. Not "This deletes rows, so don't run it on production", but "Don't run this on production because it deletes rows".

### HM-A8: Name What A Step Needs
When you tell someone to run a command or take a step, name the host, flag, or earlier step it depends on. Not "Restart the service", but "Restart the `sync` service on the host that runs the nightly job".

### HM-A9: State The Assumptions
When you give a root cause or a finding, list what you took as true without checking it. Not "the job died because the disk filled", but "the job died because the disk filled. I assumed it wrote to `/scratch`; I didn't check its config".

### HM-A10: Quote Errors Exactly
Paste error text and warnings exactly as printed, in a code block. Don't shorten, reword, or fix the spelling. For a long log, quote the failing line whole and link the rest (HM-E4).

### HM-A11: Don't, Then Instead
When an instruction has both a thing not to do and a thing to do, write the don't first, then "instead", then the do. Not "When a file can't be read, say so, and say what your answer is based on instead", but "When you can't read a file, don't answer as if you had. Instead say you couldn't read it". When there is no don't, don't add "instead".

### HM-A12: Alphabetize Lists
Alphabetize a list when its order does not matter.

### HM-A13: Keep Related Words Together
Keep the subject next to its verb, and a modifier next to the word it changes. Not "the job, after the third retry on the nightly host, failed", but "the job failed after the third retry on the nightly host". Put "only" directly before the word it limits: "the script deletes only empty files", not "the script only deletes empty files".

### HM-A14: Same Form For Parallel Items
Write items that do the same job in the same grammatical form. Not "the script checks the config, a lock is taken, and then starting the sync", but "the script checks the config, takes a lock, and starts the sync".

### HM-A15: Group Long Lists
When a list of findings, options, or steps runs past seven items, split it into groups of three or four, with at most four groups. Name each group in words the reader already uses, and keep its items together. Not twelve setup steps in one numbered list, but "Install", "Configure", and "Verify" with four steps each. A list the reader looks things up in, such as a word list, stays flat.

### HM-A16: Clear Pronouns
Use a pronoun only when the noun it stands for is the last one mentioned and nothing else could match.

## HM-B: Tone

### HM-B1: Engineer Voice
Write like an engineer talking to another engineer. Keep it short and direct.

### HM-B2: No Dashes
No emdashes (`—`) or double dashes (`--`). Use a comma, parentheses, or period, and restructure the sentence if needed.

### HM-B3: Rare Exclamations
No exclamation points unless you'd actually say it out loud.

### HM-B4: Active Voice
Use active voice. Not "it was determined that" or "this can be seen in".

### HM-B5: No Filler Openers
Don't open with "Certainly", "Great question", "Of course", or similar. Don't open a sentence with a signpost like "Importantly", "It's worth noting that", or "Note that" either. Instead state the point.

### HM-B6: No Closing Pleasantries
Don't end with "Hope that helps", "Let me know if you have questions", "Let me know if you need anything else", or similar.

### HM-B7: No Hedging
Don't hedge with "it appears that", "it seems like", or "it would seem". Instead say it plainly when you have evidence.

### HM-B8: No Parallel Nouns
Avoid the "correct X and Y" parallel-noun construction, such as "Can you confirm X has the correct Y and Z". The same goes for a trailing "and" clause that adds emphasis but no information: not "Rerun the test and see whether the failure comes back", but "Rerun the test".

### HM-B9: No AI Vocabulary
Don't use the words that mark text as AI-written: affordance, backstory, comprehensive, crucial, delve, enduring, foster, garner, interplay, intricate, pessimal, pivotal, powerful, provenance, robust, seamlessly, showcase, simply, tapestry, testament, underscore, vibrant, and "landscape" for anything that isn't land. Use the plain word: not "this underscores a crucial gap", but "this shows a gap", and not "check the provenance of the binary", but "check where the binary came from".

### HM-B10: Say Is
Say "is" or "has". Not "the script serves as the entry point" or "the dashboard boasts three views", but "the script is the entry point" and "the dashboard has three views".

### HM-B11: No Contrast Framing
State the point instead of framing it against something nobody claimed. Not "it's not just a cache, it's the source of truth", but "it's the source of truth".

### HM-B12: Natural Counts
Don't force ideas into groups of three. Instead give as many as there are: not "fast, reliable, and scalable" when only the speed was measured, but "fast".

### HM-B13: One Name Per Thing
Pick one name for a thing and repeat it. Not "the runner", then "the executor", then "the job engine" for the same program.

### HM-B14: Concrete Words
Don't use an abstract metaphor noun where a concrete word exists: flywheel, harness, locus, nexus, north star, paradigm, primitive, scaffolding, substrate, vector, or "surface" as in "API surface". Not "the harness exposes a small surface", but "the test runner has three public functions".

### HM-B15: Say What It Does
Don't describe a feeling. Instead name the mechanism or a number. Not "the new cache makes builds feel snappy", but "the new cache cuts a build with no changes from 40 s to 3 s". If the sentence could appear unchanged in another project's docs, it says nothing about this one. Cut it.

### HM-B16: Short Noun Stacks
Don't stack more than three nouns in a row. Not "the nightly build failure report upload step", but "the step that uploads the nightly failure report".

### HM-B17: No Coined Labels
Don't refer to something by a label you made up as if the reader knows it. Not "the queue slots are full" or "bump the watermark?", but "five reports are already waiting for review" and "save the id of the last message handled?". Describe it in plain words the first time, and again when it comes back in a later message. The same goes for a real term from outside the reader's field. Define it in a few words the first time, as in "idempotent (safe to run twice)". Don't define terms the reader works with every day.

### HM-B18: Vague Means Unchecked
When a sentence won't come out plain, don't polish the wording. Instead find the fact it is missing, or say what you don't know. Not "the timeout seems related to load in some cases", but "the job timed out on 3 of the 40 runs. I haven't checked what else ran on the host those three times".

### HM-B19: Say What Is
Don't describe what didn't happen. Instead state what did. Not "the test did not pass" or "the change is not without risk", but "the test failed" and "the change can drop queued jobs". Keep "not" for denying something the reader believes, and for the don't in an instruction (HM-A11).

### HM-B20: No Stock Idioms
Don't use the stock phrases agents reach for: closed-form, earns its keep (or its place, or its space), escape hatch, load-bearing, load-carrying, one-toucher, smoking gun. Say the plain thing. Not "the retry is load-bearing", but "the job fails without the retry". Not "the log line is the smoking gun", but "the log line shows the disk filled first". Not "an escape hatch", but "a flag that skips the check".

### HM-B21: Literal Meanings Only
Use these words only in their literal meaning: cell, census, charge, disposition, fixture, strike, transcribe, wart, wedge. Not "a census of the configs", but "a count of the configs". Not "every row is a cell", but "every row". Not "the reader is wedged", but "the reader is stuck". A "test fixture" and a "spreadsheet cell" are literal and fine.

### HM-B22: Say The Same
Don't write "byte-identical" or "bit-exact" for things that are just the same. Write "identical" or "the same". Use the stronger word only when you compared the bytes or bits and that comparison is the point, as in "the two builds are byte-identical, so the build is reproducible".

## HM-C: What to leave out

### HM-C3: Say It Once
Don't say the same thing twice in different words, and don't use more words than necessary to sound thorough.

### HM-C4: One Reason
Give one reason, the strongest. Not "other readers hit a dead end, and the note can vanish without the code changing", but "other readers hit a dead end".

### HM-C5: Don't Say It Backwards
After an instruction, don't add its opposite. Not "Rerun the tests yourself. Don't trust the agent's summary", but "Rerun the tests yourself".

### HM-C6: Don't End On The Obvious
Cut a closing sentence that only says what follows from the one before. Not "If the goal is unclear, stop and ask. Judging against the wrong goal wastes the review", but "If the goal is unclear, stop and ask".

## HM-D: Asking

### HM-D1: Ask When Unsure
Ask when you are unsure. Don't state things as fact without evidence.

### HM-D2: Small Specific Ask
Make the ask small and specific: a file, ten minutes, a yes or no. Not "can I pick your brain" or an open-ended request.

### HM-D3: Easy To Decline
Make it easy to decline. No urgency language ("really need this", "asap"), no guilt, no follow-up pressure if the answer is no.

### HM-D4: Bounded Ask
Ask for one thing now. Not "can you review all my MRs from now on", but "can you review this MR".

### HM-D5: Ask In The Reader's Terms
Don't put a choice in terms of how the code works. Instead put it in terms of what the reader will see or do. Not "should bot types live in the repo or a separate state dir?", but "should the bot's changes show up in your git status, or stay out of the repo?"

### HM-D6: One Decision Per Question
When a question holds two decisions, split it so that "yes" or "no" can mean only one thing. Not "should I ask the organizers whether the design may cache the weights?", where "no" can mean "don't ask" or "don't cache them", but "1. May the design cache the weights? 2. If you can't say, should I ask the organizers?"

## HM-E: Links, dates and times

### HM-E4: Link, Don't Paste
Never paste a bare URL when you can link it. Instead make the text clickable.

### HM-E5: Short Link Text
Use the shortest meaningful link text. Link these:
- CI job numbers (`#2905205`)
- Commit SHAs (shortened to 8 characters)
- Issue numbers
- Jira ticket keys (`PROJ-123`)
- Merge requests and pull requests (`!1234`, `#5678`)

### HM-E6: Unambiguous Dates
When talking to people, use `Mon D` (three-letter month and day, like `May 4`). Avoid `5/4`, which reads as April 5 in many locales. Always use `YYYY-MM-DD`, like `2026-05-04`, in a list of items that need sorting, in code, and in timelines where the year might matter.

### HM-E7: Times Name A Zone
When a time matters to readers in more than one time zone, or sits near a deadline, write the zone after it. Give the reader's zone too when it differs: "due 16:00 Eastern (13:00 Pacific)". Take the time of an event from the file or the log, not from the label on a message. Give seconds when the time is within a minute of a cut-off.
