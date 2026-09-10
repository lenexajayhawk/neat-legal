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
