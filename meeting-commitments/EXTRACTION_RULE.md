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
