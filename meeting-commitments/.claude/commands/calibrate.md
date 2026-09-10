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
