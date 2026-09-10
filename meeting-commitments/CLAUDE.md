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
