# Writing Specs

Rules for gathering and writing a spec. A spec is the requirements document a piece of work is built and accepted against, such as a service, a tool, or a library.

`DOCUMENT.md` and `HUMAN.md` apply too. A spec differs from other documents in one way: a reader uses it as a checklist, not as a story. Every statement must be findable by its ID, testable on its own, and traceable to a reason and a source.

| Section | Covers |
|---|---|
| SPEC-A | Gathering |
| SPEC-B | Document structure |
| SPEC-C | Writing statements (EARS) |
| SPEC-D | Groups, IDs, and priorities |
| SPEC-E | Completeness checks |
| SPEC-F | Not supported |
| SPEC-G | Gaps, assumptions, and decisions |
| SPEC-H | Revising and publishing |

## SPEC-A: Gathering

Gathering is most of the work. A requirement written from a guess costs more later than a gap written down now.

### SPEC-A1: Start From The Concrete Case
Before writing any requirement, name the real case the requirements must handle. It can be the failure that started the work, the test that must pass, or the user's own example. Check the finished document against that case (SPEC-E4). A spec that covers the category but not the case misses the point.

### SPEC-A2: Facts Before Requirements
Collect the facts the requirements depend on into a numbered table (`F-1`, `F-2`, ...). Give each fact its evidence: a file and line, a command and its output, or a document and page. Requirements cite facts by ID. A requirement with no fact behind it is an opinion, and a reviewer cannot check it.

### SPEC-A3: Mark Every Guess
Tag anything unverified as **GUESS** where it appears, and list it again as a knowledge gap (SPEC-G1). A guess that reads like a fact is the most expensive line in a spec.

### SPEC-A4: Primary Sources Win
Check each fact against the primary source: the code, the config, the logs, the data. Guides, slides, and summaries are secondary. When two sources disagree, record both and the disagreement, and settle it by measurement rather than by picking one.

### SPEC-A5: Record What The Old System Does
When a working implementation already exists, record what it actually does for a set of inputs and require the new one to match. Documentation describes intent; a recording shows behavior, including the parts nobody wrote down.

### SPEC-A6: Read The Bugs That Got Through
Read the bugs in the same area that reached users despite testing. Each one is a requirement the old process missed: the new work must catch it, or the spec must say why it cannot. A check that accepts every input would have caught none of them.

### SPEC-A7: Find Prior Attempts And Owners
Search for earlier efforts on the same problem, why they stalled, and who owns each piece. A stalled attempt names a risk; an owner answers a gap in one message.

### SPEC-A8: One Owner Per Research Scope
Split the research into scopes that do not overlap, such as the user-facing flow, the interfaces, the platform it runs on, third-party documentation, and history. Give each scope one owner, person or agent. Ask every owner for the same three things: facts with evidence, the requirements they imply, and the gaps they could not close.

## SPEC-B: Document Structure

Sections run in this order:

1. Title, then status, owner, and reviewers
2. Requirements at a glance: a table of areas with statement counts and the priority totals
3. Priority definitions, with one sentence per level on how to test it alone (SPEC-D6), and an ID legend
4. Plain-language summary: the problem, why it hurts, what gets built, any term the rest depends on, and the concrete case (SPEC-A1)
5. Goals (SPEC-B7), non-goals, and scope
6. The design the requirements assume, with the list of systems (SPEC-B5)
7. Facts (SPEC-A2)
8. Requirements (SPEC-C, SPEC-D)
9. Test map: each statement ID and the test that proves it (SPEC-E3)
10. Not supported (SPEC-F)
11. Assumptions, decisions, and questions (SPEC-G2)
12. Knowledge gaps (SPEC-G1)
13. Phases and gates (SPEC-G3)
14. Sources

### SPEC-B1: Lead With The Table
The at-a-glance table is the payoff (DOC-B3). A reviewer sees the size and layout of the spec before reading any statement, and can jump to the area they own.

### SPEC-B2: Legend Near The Top
Define every ID prefix in one table near the top. The usual set: `G` goal, `F` fact, `R-AREA-n` requirement group, `R-AREA-nx` statement, `N` not supported, `A` assumption, `D` decision, `Q` question, and `K` knowledge gap. A reader who meets "K-17" with no legend has to search for it.

### SPEC-B3: Non-Goals Are Requirements Too
List what the work will not do as explicitly as what it will. Unstated non-goals come back as review comments and scope creep.

### SPEC-B4: Define The Words The Spec Depends On
When the requirements depend on a term such as "reference run", "cold start", or "the platform", define it in the summary. One undefined word can make a whole area untestable.

### SPEC-B5: Name The Systems
List every system that statements are about, with one line each, such as the service, its build, a code generator, and the deploy pipeline. Each statement then names which one owes the behavior (SPEC-C3).

### SPEC-B6: Scale Down For Small Work
A spec is small when it has 10 statements or fewer. The 10 is a guess at where the full layout starts to cost more than it saves. A small spec keeps four parts: the plain-language summary, the requirements, what is not supported, and the knowledge gaps. The summary states the concrete case (SPEC-A1) and one measurable goal (SPEC-B7).

A small spec skips these:

- The at-a-glance table and the ID legend (SPEC-B1, SPEC-B2).
- The facts table. Give the evidence in each group's Source line instead (SPEC-A2, SPEC-D5).
- The search for prior attempts, and the split of research across owners (SPEC-A7, SPEC-A8).
- The test map. Name the test at the end of each statement instead (SPEC-E3).
- Phases and gates (SPEC-G3).

Every other rule still applies, such as the statement forms in SPEC-C and the checks in SPEC-E. A five-statement change spread over fourteen sections hides its five statements.

### SPEC-B7: Goals Are Measurable Outcomes
Write each goal as an outcome with a number or a check that shows it was met, and name no technology in it. Not "G-2: fast search", but "G-2: a user finds a job by name in under 2 seconds". A goal with no measure can't fail, so nobody can say the work is done. A goal that names a technology is a design choice, and belongs in the design section with its reason. Source: [1].

## SPEC-C: Writing Statements (EARS)

Write each requirement as one statement in one of the forms below. The forms are based on EARS (Easy Approach to Requirements Syntax), which was developed at Rolls-Royce and first published in 2009 [2]. This file changes two things from EARS: the keywords are in capitals, and a complex statement puts WHERE first.

| Form | Template | Use |
|---|---|---|
| Ubiquitous | The `<system>` shall `<response>`. | Always true |
| Event-driven | WHEN `<trigger>`, the `<system>` shall `<response>`. | Reaction to an event |
| State-driven | WHILE `<state>`, the `<system>` shall `<response>`. | True while in a state |
| Unwanted behavior | IF `<condition>`, THEN the `<system>` shall `<response>`. | Faults, violations, misuse |
| Optional feature | WHERE `<feature is enabled>`, the `<system>` shall `<response>`. | Configurable behavior |
| Complex | WHERE ... WHILE ... WHEN ..., the `<system>` shall `<response>`. | Several conditions at once. For a fault, use IF ... THEN in place of WHEN |

### SPEC-C1: One Obligation Per Statement
A statement holds one thing a test can pass or fail. If it has "and" between two behaviors that could be tested separately, split it. Not "the scheduler shall retry a failed job and alert after five failures", but one statement for the retry and one for the alert.

### SPEC-C2: Shall, And Nothing Softer
Use "shall" for every obligation. Never write "may", "should", "as needed", "as appropriate", "etc.", or "and so on": each one leaves the reader to decide what is required. If a behavior is optional, make it a WHERE statement (SPEC-C6).

### SPEC-C3: Name The Subject
Start the response clause with the system that owes the behavior, from the list in SPEC-B5. Not "errors shall be logged", but "the service shall log each rejected request with its client ID".

### SPEC-C4: Make It Measurable
Use real names and numbers: the endpoint, the field, the limit, the unit. A configurable value names its default and where the default came from. Not "the service shall respond quickly", but "the service shall return a response within 200 ms of receiving a request".

### SPEC-C5: Condition First
The EARS keyword and its condition come before "shall", as in HM-A7. A reader scanning for the case they care about reads only the start of each line.

### SPEC-C6: Optional Behavior Gets WHERE And A Default
Every WHERE statement names the option and its default state. A feature with no stated default gets a different default in every deployment.

### SPEC-C7: Faults Say What Gets Reported
An IF statement says what the system does and how it reports it: the error code, the counter, the log line, the alert. "Shall handle the error" is not testable.

### SPEC-C8: What, And How Only With A Reason
State what the system must do, not how to build it. Write a how only when it is itself a constraint, and give the reason in the group's Why. An example is "generated from the schema file, so the next service reuses the generator".

## SPEC-D: Groups, IDs, And Priorities

### SPEC-D1: Group Layout
Put related statements under one group, in this layout every time (DOC-B4):

```markdown
**R-QUEUE-2: Job retry (P0).** *Why:* a failed job that is never retried blocks the jobs queued behind it. *Source:* F-4, F-7.
- **R-QUEUE-2a.** WHEN a job fails with a timeout or a connection error, the scheduler shall requeue it after 30 seconds (the default, from F-4).
- **R-QUEUE-2b.** IF a job has failed 5 times (the default, from F-7), THEN the scheduler shall move it to the dead-letter queue and log its job ID at error level.
- **R-QUEUE-2c.** WHEN the scheduler moves a job to the dead-letter queue, the scheduler shall record the job's last error with it.
```

### SPEC-D2: Stable IDs
An ID is `R-<AREA>-<n>` for a group and `R-<AREA>-<n><letter>` for a statement. Write AREA in capital letters only, with no digits or hyphens, so one search pattern matches every ID. Never renumber: reviews, tests, and tickets cite the IDs. A new statement takes the next letter, a new group the next number, and a deleted one leaves its number unused.

### SPEC-D3: Priorities
Use three levels and define them in the document. P0 means the work is meaningless without it, P1 means it is needed to be useful, and P2 means later. Set the priority on the group; a statement that differs says so in its own label.

### SPEC-D4: Every Group Has A Why
Give each group one sentence on why it exists, preferably tied to a fact or a bug that got through. A requirement nobody can justify gets cut, not kept.

### SPEC-D5: Every Group Has A Source
Point each group at the facts (F-n), gaps (K-n), or evidence behind it. Reviewers check the source, not the author.

### SPEC-D6: Each Priority Level Ships Alone
The P0 groups alone must describe something that runs and can be tested, with no P1 or P2 group built. For each priority level, write one sentence on how to test it with only that level and the ones above it in place. If P0 can't run without a P1 group, that group is P0, or the split between them is wrong. This is what lets the thinnest version be built and checked first. Adapted from [1], which makes each user story testable alone.

## SPEC-E: Completeness Checks

### SPEC-E1: Ask What Happens Otherwise
For each WHEN statement, write the IF statement for the trigger arriving at the wrong time, twice, or never. Most missing requirements are the "otherwise" of one that exists.

### SPEC-E2: Walk The Standard Faults
Check every area against this list:

- A restart in the middle of an operation
- Input that matches nothing known
- A value outside the valid range
- A full queue or buffer
- A response that never arrives
- A repeated request
- A request before the system is ready
- A version mismatch between the system and the data it was built from

### SPEC-E3: Every Statement Maps To A Test
Keep a table, the test map, from each statement ID to the test, check, or review item that proves it. Every statement that forbids or limits something also needs a negative test, which breaks the rule and checks that the violation is reported.

### SPEC-E4: Run The Concrete Case
Walk the case from SPEC-A1 through the finished requirements, step by step. Every step must be covered by a statement, a non-goal, or a gap.

### SPEC-E5: Devil's Advocate Before Review
Run `DEVILS_ADVOCATE.md` on the draft and apply its Change items before sending it to reviewers. The cheapest objection is the one you raised yourself.

### SPEC-E6: Two Engineers, One Implementation
For each statement, ask whether two engineers working apart would build the same thing. If they could differ, name the word or missing case that lets them, and fix it. Not "the service shall count active users", but "the service shall count each user with at least one login in the last 30 days".

### SPEC-E7: Check The Plan And Tasks Against The Spec
When a plan or a task list is written from the spec, check them against each other in both directions. Every task names the statement ID it builds, and every statement has at least one task. A task with no statement is work nobody asked for. A statement with no task doesn't get built, and nobody notices until acceptance. Run the check again after each edit to either one. Source: [1], the `analyze` command.

## SPEC-F: Not Supported

### SPEC-F1: List It, Say Why, Say What Happens Instead
Write the things the system will not do as a table. After the ID, give three columns: what is not supported, why not, and what the system does instead. "Why not" stops the same request coming back in every review, and "instead" tells the reader the behavior is defined rather than forgotten.

## SPEC-G: Gaps, Assumptions, And Decisions

### SPEC-G1: Knowledge Gaps Carry Their Own Plan
Give each unknown an ID (`K-n`) and say why it matters. Say how to settle it (a command, a run, a person to ask) and which requirements it blocks. When that table runs past four text-heavy columns, split it into an overview (ID, gap, blocks) and a detail table (ID, why, how to settle).

### SPEC-G2: Assumptions, Decisions, And Questions
Keep three short lists. Assumptions (`A-n`) are what the spec takes as true until someone confirms it. Use an assumption for something you accept without checking, and a GUESS with a knowledge gap (SPEC-A3) for something you plan to check. Decisions (`D-n`) are already made, each with its reason. Questions (`Q-n`) need an answer from a named person or group, each with a recommended answer so the reply can be one word.

### SPEC-G3: The First Gate Settles What Could End The Project
Order the phases so the first gate answers the gaps that could end the project. Typical ones are capacity, licensing, and whether the reference behavior can be recorded at all. Each phase names its exit gate and the gaps it settles.

### SPEC-G4: Don't Hand A Builder An Open Gap
Before the spec goes to a builder, person or agent, mark each statement that an open gap or a guess blocks. Write the mark as "blocked by K-3", or take the statement out until the gap is settled. A builder treats every statement as settled, and an agent builds a guess as if it were a requirement (AI-A4). Hand the spec over only after the plan built from it is agreed (AI-A1).

## SPEC-H: Revising And Publishing

### SPEC-H1: Counts Track The Body
The at-a-glance table, the priority totals, and any "N statements" in the text are part of the body (DOC-D1). Regenerate them after every edit rather than editing them by hand.

### SPEC-H2: No Dangling References
Every requirement, fact, and gap ID the document mentions must be defined in it. Check after each edit:

```bash
doc=SPEC.md
if [[ ! -f "$doc" ]]; then
  echo "ERROR: $doc not found. Set doc to the path of the spec." >&2
else
  comm -23 \
    <(grep -o -E '\b(R-[A-Z]+-[0-9]+[a-z]?|[FK]-[0-9]+)\b' "$doc" | sort -u) \
    <(grep -o -E '^[[:space:]]*([-*] )?\*\*R-[A-Z]+-[0-9]+[a-z]?|^\| *(\*\*)?[FK]-[0-9]+' "$doc" | sed -E 's/^[-*| ]*//' | sort -u)
fi
```

The command prints each ID that is mentioned but never defined, and nothing when every reference is defined. It counts a requirement as defined where its bold ID starts a line or a list item. It counts a fact or a gap as defined where its ID starts a table row.

### SPEC-H3: Edit Markers Stay In The Draft
Markers such as "(new)" or "changed since v2" help reviewers of a draft. Strip them from any published copy, whose readers never saw the earlier version.

### SPEC-H4: One Source For Rules That Become Code
When statements will be compiled into checks or tests, keep the statement text as the input to the generator. Two copies of a rule, one in the spec and one in the code, end up different within a release.

## References

1. GitHub, [Spec Kit](https://github.com/github/spec-kit), at commit `3a826c99`, 2026-12-16. The rules above use its spec template and its `analyze` command (`templates/commands/analyze.md`).
2. Alistair Mavin, [EARS: Easy Approach to Requirements Syntax](https://alistairmavin.com/ears/), read 2026-12-17.
