# Review of the step check: step-01-what-ai-actually-is

Checked on 2026-12-23 with the work-checker skill. The code's report is [step-check.md](step-check.md), saved unedited. Everything in part 2 is Claude's reading: check each quote yourself before you act on it.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/step-check.md`](step-check.md) | 1 |

- [ ] **"No check log (a table with a Result, What I found, My verdict, Passed? or Confirmed by me column) was found in the step's folder"**. False alarm for this step: the learner did the checking in the step's own log, `work/field-notes.md` (rows 1–31), which has no column with those names because step 01 uses its own layout ("Answer with its source and quote", "Where it came from", "Right? and how I know"). Step 01 does not ask for a separate `work/my-checks.md`. Evidence of the checks in `field-notes.md`: row 5 (quote found word for word in the policy), rows 6–9 (push-back, memory, 93 days), rows 10–12 (C001 against Step 00 total 10,211.79), row 14 (rate against SBP's own website), rows 26–28 (Job B quotes found in the policy), rows 29–31 (rule test before/after and the interest question). Check: the step README, "Check it": "Most of these are already columns in your log, so this is one read of `work/field-notes.md`."

## Claude's review: leads to check yourself

### Check it (step README)

- [ ] **Every row has your verdict — evidence found.** All 31 rows have "Where it came from" and "Right? and how I know" filled. Quotes checked: e.g. row 5 quotes 4.1; row 14 checks the rate against SBP's own website.
- [ ] **Tokens vs words (➕ 1a) — evidence missing.** No tokenizer rows appear in `field-notes.md`. Instruction 1a is marked ➕ and skipped on the core path, so this is expected; do it only if you want the extension.
- [ ] **Same question, different words — evidence found.** Rows 1–4 give the answers and the days (14, 30, 30 + £250) and row 4 says the Copperleaf question gave "no number: said it could not quote Copperleaf's policy verbatim". Row 3 now adds what changed and what stayed: "What changed across rows 1–3: the days (14, 30, 30), the amount and currency (£250), the warning and who approves; what stayed the same: the five-line shape, a hold rule with a credit-limit clause, an approver, and the same confident tone with no source."
- [ ] **The quote was found, and it's the right one — evidence found.** Row 5 quotes 4.1 word for word and is the current rule (version 4.0, not Appendix A); row 6 says it "Held to 60 days" on push-back and named Appendix A's old 3.2 rule.
- [ ] **The same chat remembers, a new chat forgets, and you can say why — evidence found.** Row 7: "The app sent the whole chat again in the context window, not model memory"; row 8: "the model is stateless" and the new chat had an empty window; row 9: the rule and dates pasted back gave 93 days, on hold.
- [ ] **Checked against Step 00 — evidence found.** Rows 10 and 11 both give 5 invoices and 10,211.79, marked against "my Step 00 checked total (10,211.79)"; row 12 says the app and its shell tool ran the code, not the model.
- [ ] **Training vs web — evidence found.** Row 13: 11%, "Training only", wrong against SBP's site (12.00%); row 14: 12.0%, page named, quote given, "I opened sbp.org.pk (23 Dec 2026)".
- [ ] **Four spectrums — evidence found.** Rows 19, 20, 21, 22 each place both tasks and name what pushed the limit out; row 22 honestly says the steerability limitation end was not seen ("only one end of the spectrum showed for steerability in this run").
- [ ] **The cheaper setting was tested, not guessed — evidence found.** `work/model-choices.md` has the dated picks, the **Tested** grid (Job A low and max; Job B low run 1, low run 2, max), both Job A runs give 5 / 10,211.79 and note the added "$"; Job B quotes found in the policy; note that times were not recorded because the runs went in parallel.
- [ ] **Your answer to Rosa is grounded — evidence found.** `NOTES.md`, "My reply to Rosa": says it had no policy in front of it, "only had what it learned in training, so it predicted a likely-sounding number", links "90 days" to version 3.2 Appendix A, and names a fix tested in this step.
- [ ] **The rule works — evidence found in the log, see the lead below.** Rows 29–31: before the rule the answer was a paraphrase ("no exact quote", section 4 only); after it, section 4.1 quoted word for word plus 4.2–4.4, 5.1, Appendix A and B; the interest question said "the files don't cover interest" and named sections 2.1, 4.1, 5.1. Lead: there is no persistent project-instructions file in this repo (free route / OpenCode); the new line appears only in `NOTES.md` and in rows 30–31. Decide where you keep it (for example paste it with the A7 lines at the start of each session) so it really is in force for the next steps.

### Submission checklist

- [ ] `work/field-notes.md`, every answer with a verdict, plus four Spectrum rows — **evidence found** (rows 1–31, rows 19–22 are the Spectrum rows).
- [ ] `work/model-choices.md`, dated, with its Tested section and grid — **evidence found** ("Dated: 2026-12-23"; "## Tested"; grid rows).
- [ ] **Checked:** every answer marked right or wrong with how you know — **evidence found** (rows 1–3 "Wrong (a made-up rule)"; row 4 "Partly"; row 5 "I found the quote word for word"; row 14 "I opened sbp.org.pk"; rows 10–11 against Step 00 total).
- [ ] Your project instructions have the new line — **can't tell from the files / missing a persistent place.** The line is shown in `NOTES.md`: "When you answer from a file, name the section and quote the exact line. If the files don't cover it, say so plainly." On the free route there is no Claude project instructions pane, and bootcamp files cannot be edited; keep it with the A7 standing lines you paste at the start of each session.
- [ ] `NOTES.md`: the answer to Rosa, and how the two apps compared (optional ChatGPT part) — **Rosa answer found**; the ChatGPT part was not done (optional, earns no extra points), so the two-app comparison is not applicable.
- [ ] `NOTES.md`: route and hours in class, at home and in total — **evidence found** ("Route: free"; "Hours: in class 0 · at home 3.5 · total 3.5").
- [ ] **Check yourself:** did the book's round on your own, without AI help, and `NOTES.md` records each exam-domain score and the sections to re-read — **evidence found** since the re-run of 23:06: `NOTES.md` records "Chapter quiz: 8/10", the missed lessons "0.1.1 The machine" and "0.1.5 Choose a model in your app", domain 2 at 1/1 and domain 3 at 1/1, and the other four domains marked "not shown by the quiz". Note: the quiz page itself showed only those two domains, so four domains have no score from this round.
- [ ] **Reflection:** `NOTES.md` ends with the three answers in your own words — **evidence found** (three bullets under "## Reflection", specific to this step).
- [ ] Committed and pushed — **not yet** (expected: you commit after this check).

## 3. Not checked

- Whether the OpenCode subagents saw any repo context they shouldn't have: the log already notes this as contamination in rows 4, 8 and 29; the learner should keep that in mind for the bare-model tests.
- The book's Check yourself quiz gave domain scores only for domains 2 and 3; domains 1, 4, 5 and 6 were not shown by the quiz page.
- The optional ChatGPT repeat.

## 4. Your decisions

- [ ] Decide whether to read 0.1.1 The machine and 0.1.5 Choose a model in your app again, the two lessons the quiz missed (both domains scored 1/1, so nothing is under 70 percent).
- [ ] Decide whether to add one line to rows 1–3 about what stayed the same — done in row 3 on 2026-12-23.
- [ ] Decide where the new quote-the-source line lives on your free-route setup (paste it with the A7 lines in each new session, and keep it in `NOTES.md`).
- [ ] Review the changed files in GitHub Desktop (only `step-01-what-ai-actually-is/` should be new/changed), then commit with `step-01: where answers come from` and push.
