# Handoff: recreate the meeting-commitments project

Paste this whole file into Claude Code on the machine where the project should
live, with this instruction:

> Recreate every file below, exactly as shown, relative to the current folder.
> Create folders as needed. Do not change any content. Then read CLAUDE.md and
> tell me what setup steps remain.

Each file is fenced with four backticks. Everything between the fences is the
file's content, byte for byte.

## File: `CLAUDE.md`

````
# Meeting commitments from Pocket

## What this project is

Sam records meetings and calls on a Pocket device. The recordings pile up and the
follow-ups live in his head. This project reads those recordings through Pocket's
MCP server and produces one block, in a fixed shape, that Sam pastes onto his daily
OneNote page: what he owes, what he is owed, decisions made, questions left open,
and draft follow-up messages he can send.

Right now this is **step one: prove the extraction by hand.** Nothing is
automated. Nothing is sent. Nothing is written to OneNote by the model. Sam runs it,
reads it, pastes it, and grades it. When three runs in a row come back clean,
step two (a Power Automate flow in the Principal tenant that writes the page and
sends the follow-ups) starts. Step three is scheduling the run nightly.

## Hard rules

1. **Never send anything.** Drafts are text in the run file. No email, no Teams, no
   calendar, no task created anywhere. Even if a tool for that is available.
2. **Never commit run output.** `runs/` and `calibration.md` are gitignored because
   they contain Principal meeting content. Do not rename, move, or copy them into a
   tracked path. If in doubt, leave the file where it is and tell Sam.
3. **Never invent a person.** Speaker labels come from Pocket or they are
   `Unknown speaker`. See the rule file.
4. **The rule file is the spec.** `EXTRACTION_RULE.md` decides what is extracted and
   how it is formatted. When Sam's feedback disagrees with the output, the fix goes
   into that file, not into ad-hoc instructions in chat.
5. **Preserve the strength of what was said.** A "maybe" never becomes a "will".

## Setup (once, on Sam's own machine)

This folder should live **outside any git repository** on the machine where it
runs. Copy it out of `neat-legal` to somewhere like `~/work/meeting-commitments`
before first use. The gitignore is a safety net, not the plan.

1. Get a Pocket API key. Pocket's docs cover this at
   https://docs.heypocketai.com/docs/mcp (API key or OAuth; API key is simpler for
   Claude Code). Keys start with `pk_`.
2. Put it in the environment, not in a file that could be committed:
   ```
   export POCKET_API_KEY=pk_...
   ```
   Or add that line to a local `.env` in this folder (gitignored) and source it.
3. Open Claude Code in this folder. The project `.mcp.json` registers the Pocket
   server and reads the key from the environment. Approve the server when asked.
   If the project config gives trouble, the direct command is:
   ```
   claude mcp add pocket --transport http https://public.heypocketai.com/mcp \
     --header "Authorization: Bearer $POCKET_API_KEY"
   ```
4. Check the connection: ask Claude to list the five most recent recordings. If
   titles and dates come back, setup is done.

## Running an extraction

```
/extract 5
```

That runs the procedure in `.claude/commands/extract.md` on the five most recent
recordings and writes `runs/YYYY-MM-DD.md`. Pass a different number, or a date
range like `/extract 2026-09-08..2026-09-10`, to change the scope.

Then:

1. Open the run file. Read it against the meetings you remember.
2. Mark each item `✅` `✏️` `❌` `➕` per section 8 of the rule file.
3. Paste the block onto today's OneNote page. Send any drafts you want to send, from
   your own mail client, after editing.
4. Run `/calibrate` to append your marks to `calibration.md` and get a short list
   of proposed edits to the rule file. Accept the ones that are right.

## What the model does on each run

- Reads the rule file fully before touching a transcript. Every time.
- Pulls the transcript, Pocket's summary, action items, and speakers for each
  recording in scope. The transcript is the source of truth. Pocket's summary and
  action items are hints, never copied through; every item must trace to a quote.
- Extracts per the rule. Produces the block per the template. Writes it to
  `runs/<run date>.md`, creating the file or appending a second block if one exists
  for that date.
- Ends with the Extraction notes section filled in honestly: what it was unsure
  about, what it skipped, which recordings had no speaker labels.

## Known open issues

- A community report says speaker names assigned in the Pocket app may not come
  through the MCP connector. First run will tell us. If names are missing, the
  workaround is a `speakers.md` alias file mapping "Speaker 2 in recording X" to a
  name, maintained by Sam, read by the model. Do not build this until it is needed.
- Long transcripts (50k+ characters) may need to be read in sections. Read all of
  it; do not extract from the first half and stop.

## Roadmap

- **Step 1 (now):** manual runs, calibrate the rule. Exit: three clean runs.
- **Step 2:** Power Automate flow in the Principal tenant. Trigger: an email from
  Sam to himself with a fixed subject. Actions: append the block to the daily
  OneNote page; create draft emails for each follow-up. The model's job stays the
  same; it just emails the block instead of writing a file.
- **Step 3:** nightly scheduled run (Claude Code routine or Cowork scheduled task)
  plus a short morning brief: due today, overdue more than a week, clients gone
  quiet. Pre-meeting: open items involving today's attendees.
````

## File: `EXTRACTION_RULE.md`

````
# Extraction Rule

This is the contract for turning a Pocket recording into a block Sam can paste onto
his daily OneNote page. It is written for a model reading a transcript, and for Sam
reviewing what the model produced. If the two of them disagree about an item, this
document is what gets edited.

The bar: **would Sam have written this down himself, if he'd had the time?**
If yes, it belongs. If no, it is noise, and noise is worse than nothing because it
makes the block untrustworthy.

---

## 1. What counts

### Commitment

A commitment has all four of these:

1. **A person** who owns it. A named individual, or a role that maps to one person
   ("the vendor rep", "my EA"). "We", "the team", "someone" is not a person unless
   the transcript makes clear who "we" is.
2. **A deliverable** specific enough that you could tell whether it happened.
   "Send the client list", "get an answer from Legal", "set up time with Dana".
   "Look into it", "think about it", "keep an eye on it" are not deliverables.
3. **A time**, stated or implied. Explicit ("by Friday"), implied by context
   ("before the steering committee", "for the next call"), or absent. Absent is
   allowed; it is recorded as `due: none`.
4. **Standing.** Said by the person who owns it, or accepted by them when someone
   else assigned it. "Can you send that?" followed by "Yep" is a commitment.
   "Can you send that?" followed by silence or a topic change is an open question.

Strength of language is preserved, never upgraded. "I'll try to", "I might",
"if I get to it" is recorded with the hedge in the quote and confidence `low`.
"I will", "I'll have it to you", "consider it done" is `high`.

### Decision

A choice that closes a question, stated as settled by someone with the authority to
settle it, and not reopened later in the same recording. Record who made it and
the one-line reason if one was given. "Let's go with option B" from Sam is a
decision. "I lean toward B" from anyone is not.

### Open question

Something raised that needs an answer, that nobody took ownership of before the
recording ended. These are the things that quietly stall. Record who raised it and
who plausibly should own it, marked as a guess.

### Not extracted

- Brainstorming, hypotheticals, "we should someday".
- Status updates with no forward obligation ("the load finished last night").
- Anything already recorded once in this run. A commitment repeated three times in
  one meeting is one item, with `reaffirmed: yes`.
- Small talk, scheduling chatter that resolved inside the meeting, pleasantries.
- Anything about Neat or other personal projects, unless Sam explicitly said
  "note this" or similar. Tag it `NEAT` and put it at the bottom if it does appear.

---

## 2. Buckets

Every extracted item lands in exactly one:

| Bucket | Meaning |
|---|---|
| **Sam owes** | Sam is the owner. |
| **Owed to Sam** | Someone else owes Sam, or owes Sam's team something Sam is waiting on. |
| **Others' commitments** | A commitment between two other people that Sam should know about but does not own. Tracking only. Keep this short; if it would not matter to Sam if it slipped, leave it out. |
| **Decisions** | As defined above. |
| **Open questions** | As defined above. |

---

## 3. Threads

Every item gets one thread tag:

| Tag | Covers |
|---|---|
| `CLIENTS` | The 35-client issue. Any item that names a client or the remediation effort. |
| `HARD-DOLLAR` | The group hunting for AI projects with hard-dollar benefit. |
| `TEAM` | The 37-person overhaul: roles, skills, morale, individual conversations, the self-service shift. |
| `OTHER` | Everything else at Principal. |
| `NEAT` | Personal projects. Should be rare. |

If an item genuinely straddles two, pick the one whose slip would hurt more and
mention the other in the note.

---

## 4. Fields per item

```
- [ ] <what, as a verb phrase, ≤ 15 words>
      owner: <name or "Unknown speaker">   owed to: <name or "—">
      due: <YYYY-MM-DD | YYYY-MM-DD (inferred) | none>
      thread: <CLIENTS | HARD-DOLLAR | TEAM | OTHER | NEAT>
      confidence: <high | med | low>
      source: <recording title> @ <~mm:ss or "unknown">
      quote: "<≤ 20 words, verbatim>"
      note: <optional, one line>
```

Decisions and open questions use the same shape, with `owner` meaning "who decided"
or "who raised it".

### Dates

All relative dates resolve against the **recording date**, not today.

| Said | Recorded as |
|---|---|
| "by Friday", "end of week" | The Friday of the recording's week. If recorded on a Friday, the following Friday, `(inferred)`. |
| "next week" | Friday of the following week, `(inferred)` |
| "end of month" | Last business day of that month |
| "before the steering committee" (or any named meeting) | `none` plus `note: before <meeting name>`; do not guess the meeting date |
| "soon", "shortly", "when I get a chance" | `none` |
| "tomorrow" | Recording date + 1 day, skipping weekends, `(inferred)` |

### Speakers

- Sam is the device owner. First-person singular from the device owner is Sam.
- If the transcript has speaker labels, use them exactly. Never "correct" a name.
- If labels are missing or say "Speaker 2", use `Unknown speaker` and add
  `note: probably <name>, from context` only when the transcript itself supports it
  (someone is addressed by name, or introduces themselves). Never infer a name from
  the calendar, the meeting title, or general knowledge of who Sam works with.
- A commitment with an unknown owner is still extracted. Unknown owner is a finding
  in its own right: it tells Sam the speaker labels need fixing.

### Confidence

- `high`: all four commitment tests clearly met, plain language.
- `med`: one element is inferred (due date, owner from context, deliverable slightly vague).
- `low`: hedged language, or two elements inferred. Still extracted; Sam decides.

---

## 5. Output template

One block per run, covering every recording in the run. This is what gets pasted
onto the daily page. Keep the headers exactly; Sam's eye will learn them.

```
## Meetings — <run date>
Recordings: <n>  ·  Span: <earliest recording date> to <latest>

### Sam owes
- [ ] ...

### Owed to Sam
- [ ] ...

### Others' commitments
- [ ] ...

### Decisions
- ...

### Open questions
- ...

### Follow-up drafts
(Never sent. Sam reads, edits, sends.)

**To:** <name>  ·  **Re:** <subject, ≤ 8 words>  ·  **Thread:** <tag>
<Three sentences at most. Sentence one names the thing. Sentence two names the
date. Sentence three offers help or asks the one question that unblocks it.
No "hope this finds you well". No "per our conversation". Sam's voice: direct,
warm, short.>

### Extraction notes
- <anything the model was unsure about, speaker-label problems, recordings that
  had nothing in them, recordings that were cut off>
```

Empty buckets are shown with `- (none)` so Sam knows they were checked, not skipped.

Order within a bucket: earliest `due` first, `none` last. Within the same due,
`CLIENTS`, then `HARD-DOLLAR`, then `TEAM`, then `OTHER`.

---

## 6. Follow-up drafts: when to write one

Write a draft when **all** of these hold:

- The item is in **Owed to Sam** or is a **Sam owes** item that is a message
  (Sam promised to send something written).
- The other party is a named person.
- The item is `high` or `med` confidence.

Do not write drafts for `low` confidence items, for decisions, or for anything in
**Others' commitments**. Sam does not chase things he does not own.

---

## 7. Worked examples

**"I'll get the revised client list over to you by Thursday."** (Sam, Tuesday)
→ Sam owes · due: that Thursday · high. Draft: no (not a message to someone else,
it is the deliverable itself).

**"Can someone from your side confirm the reconciliation numbers?"** (Sam, to a
vendor) — reply: "Yeah, I'll have Priya run it, should be this week."
→ Owed to Sam · owner: Priya · owed to: Sam · due: Friday (inferred) · med
(deliverable owned by proxy). Draft: yes, to the vendor rep, since they accepted it.

**"We really ought to look at whether Copilot can do the tier-one tickets."**
→ Not extracted. No owner, no deliverable. If Sam wants to track it he will say so.

**"Okay, we're going with the phased rollout, three waves, starting with the
reporting team."** (Sam)
→ Decision · owner: Sam · thread: TEAM · high.

**"Who actually owns the data quality rules for those accounts?"** — nobody answers,
topic moves on.
→ Open question · raised by: whoever spoke · thread: CLIENTS · note: unowned.

**"I'll try to get to the benefits model this week, no promises."**
→ Sam owes · due: Friday (inferred) · **low** · quote preserves "no promises".

**Speaker 3: "I'll send you the deck after this."** — no label, nobody named.
→ Owed to Sam · owner: Unknown speaker · high on the commitment, note that the
speaker is unidentified. This goes in Extraction notes too.

---

## 8. Calibration

After each run Sam marks every item in the run file:

- `✅` correct as written
- `✏️` correct but wrong field (due, thread, owner, confidence), with the fix
- `❌` should not have been extracted
- `➕` (added by Sam) something the model missed, with the quote if he can find it

Those marks get appended to `calibration.md` with the run date. When a pattern
shows up twice, this rule gets edited, not the prompt. Three clean runs in a row
(no `❌`, no `➕`) is the signal to move to step two: automating the write to OneNote.
````

## File: `.mcp.json`

````
{
  "mcpServers": {
    "pocket": {
      "type": "http",
      "url": "https://public.heypocketai.com/mcp",
      "headers": {
        "Authorization": "Bearer ${POCKET_API_KEY}"
      }
    }
  }
}
````

## File: `.gitignore`

````
# Run outputs contain Principal meeting content. They never leave the machine.
runs/*
!runs/.gitkeep
calibration.md
.env
````

## File: `.claude/commands/extract.md`

````
Run a commitment extraction over Pocket recordings.

Scope: $ARGUMENTS
- A bare number N means the N most recent recordings.
- A range like 2026-09-08..2026-09-10 means every recording dated in that range, inclusive.
- Empty means 5.

Procedure. Do every step; do not skip ahead.

1. Read `EXTRACTION_RULE.md` in full. It is the spec for everything below.
2. Using the Pocket MCP tools, list recordings and select the ones in scope. Print
   the list (title, date, duration, number of speakers) before going further, so
   the scope is visible.
3. For each recording, fetch the full transcript, the Pocket summary, the action
   items, and the speakers. Read the entire transcript. If it is long, read it in
   sections and keep going until the end. Note whether speaker labels are real
   names or generic labels.
4. Extract per the rule. Every item must have a verbatim quote of 20 words or
   fewer from the transcript. Pocket's own summary and action items are hints to
   check your work against, not a source to copy.
5. Deduplicate within and across recordings. The same commitment in two meetings is
   one item with `reaffirmed: yes` and both sources listed.
6. Resolve dates against each recording's date, per the rule's date table.
7. Write follow-up drafts only where section 6 of the rule allows.
8. Produce the block exactly per the output template in section 5. Empty buckets
   show `- (none)`.
9. Write it to `runs/<today's date, YYYY-MM-DD>.md`. If that file exists, append a
   horizontal rule and the new block.
10. Reply in chat with: the path written, the count per bucket, and the Extraction
    notes section verbatim. Do not paste the whole block into chat.

Hard rules from `CLAUDE.md` apply: send nothing, invent nobody, keep the strength
of language as spoken.
````

## File: `.claude/commands/calibrate.md`

````
Fold Sam's review marks back into the rule.

1. Open the most recent file in `runs/` (or the one named in $ARGUMENTS).
2. Find every item marked ✅ ✏️ ❌ or ➕. If no items are marked, stop and say so.
3. Append a section to `calibration.md` (create it if missing):
   ```
   ## <run date>
   ✅ <n>  ✏️ <n>  ❌ <n>  ➕ <n>
   - ❌ <item, one line> — <why it was wrong, in Sam's words if he gave them>
   - ✏️ <item> — <field> was <old>, should be <new>
   - ➕ <item Sam added> — <quote if present>
   ```
4. Read all of `calibration.md`. Look for any mistake that has now appeared in two
   or more runs.
5. For each repeated pattern, propose one specific edit to `EXTRACTION_RULE.md`:
   quote the current text, give the replacement text, and say which calibration
   entries it addresses. Do not edit the rule file yourself; Sam accepts or rejects
   each proposal.
6. Report the clean-run streak: how many of the most recent consecutive runs had
   zero ❌ and zero ➕. At three, say that step two can start.
````

## File: `runs/.gitkeep`

Empty file. Just create the `runs/` folder with an empty `.gitkeep` inside.
