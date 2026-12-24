# Review of the step check: step-02-markdown

Checked on 2026-12-24 with the work-checker skill. The code's report is [step-check.md](step-check.md), saved unedited. Everything in part 2 is Claude's reading: check each quote yourself before you act on it.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/step-check.md`](step-check.md) | 0 |

No exceptions. The checker found the three files the step asks for (`work/credit-policy-summary.md`, `work/policy-check.md`, `NOTES.md`), every part of `NOTES.md` filled in, and the check log `work/policy-check.md` with 33 rows and 0 rows with no result.

## Claude's review: leads to check yourself

### Check it (step README)

- [ ] **Every row has your verdict - evidence found.** All 33 rows in `work/policy-check.md` have Claude's flag and a filled `My verdict`. The verdicts say how the learner knows: "quote found in section X, word for word" (for example rows 1, 2, 4 and 6), the four changed rules compared with the sections they cite (rows 3, 5 and the credit-note/write-off rows), and the hold rule marked "checked in Step 01". Claude's flag is never the verdict: the verdict column is the learner's.
- [ ] **No superseded rule - evidence found.** Row 3 says 30 days is the current rule, not Appendix A's old 45 days; row 5 says only `customers.csv` is the valid limit source, not the old 2025 sheet; the credit-note row gives 2,500, not the old 1,000. No bullet in `credit-policy-summary.md` cites Appendix A.
- [ ] **Every condition is whole - evidence found.** The hold rule (row 8, section 4.1, cross-checked in Step 01) keeps both halves: more than 60 days overdue or more than 10 percent over the limit.
- [ ] **Nothing needed is left out - evidence found.** Below the table, `policy-check.md` lists the left-out rule groups the team needs (bank and contact detail changes 9.1-9.4, customer data and AI tools 10.1-10.4, and a new customer's first order 2.3), and they are now added to the summary (rows 23-31) with their sections.
- [ ] **One page - evidence found.** `credit-policy-summary.md` has 33 bullets (still one page), and its top has the version, effective date and owner line: "Version 4.0 · Effective 1 March 2026 · Owner: Rosa, Finance Manager".
- [ ] **The five payments are the five largest - evidence in `NOTES.md`.** `NOTES.md`, "What the payments table looked like", records the same five payers and amounts in all three shapes and says the amount column was sorted largest first in the spreadsheet; the five match the README answer key (Westgate 2,838.61, Northfield 1,946.95, Tall Pines Lodge 1,678.28, Greenway 1,637.58, Maple Court 1,536.39). The learner confirmed on 2026-12-24 that the manual Notepad, email and spreadsheet checks were actually done.
- [ ] **It works alone - evidence found.** `NOTES.md`, "The page-only chat's three answers": hold (4.1), credit note of 1,800 (6.3, Finance Manager up to 2,500) and payment terms (2.1, 30 days), each matched a checked row and added nothing the page didn't say.
- [ ] **The rule works - evidence found, with the same free-route note as Step 01.** `NOTES.md`, "Rule test (before and after)": before the line, the fresh chat gave the right limits but no per-line sections; after adding "When you summarise rules, end each line with its section, and use only the rules in force.", each line ended with its section (6.3, 7.2, 7.1) and gave today's limits (2,500, not the old 1,000). There is no persistent project-instructions pane on this free route, so keep this line with the Step 01 quote-the-source line and the A7 standing lines that are pasted at the start of each new session.

### Submission checklist

- [ ] `work/credit-policy-summary.md`, each rule marked with its section - **evidence found** (33 bullets, every one ends with a section mark; version, effective date and owner at the top).
- [ ] `work/policy-check.md`, every row with Claude's flag and your verdict and how you know, and the left-out rules - **evidence found** (33 rows, all verdicts filled; 3 left-out groups below the table).
- [ ] Optional: `work/chatgpt-summary.md` - not done (optional, earns no extra points), so the ChatGPT comparison is not applicable.
- [ ] **Checked:** every bullet compared with the policy by you, the page fixed, the five payments sorted, and no Appendix A rule used - **evidence in `policy-check.md` and `NOTES.md`** (see the lead above on the manual five-payments check).
- [ ] Your project instructions have the new line - **can't tell from the files / no persistent place on the free route.** The line is shown in `NOTES.md`, "Rule test (before and after)": "When you summarise rules, end each line with its section, and use only the rules in force." Keep it with the other standing lines pasted at the start of each session.
- [ ] `NOTES.md`: the page-only test, your reply to Rosa, and how the two apps compared (if you did the optional ChatGPT part) - **evidence found** ("The page-only chat's three answers", "My reply to Rosa"; ChatGPT part not done).
- [ ] `NOTES.md`: route and hours in class, at home and in total - **evidence found** ("Route: free"; "Hours: in class 0 · at home 2 · total 2").
- [ ] **Check yourself:** did the book's round on your own, without AI help, and `NOTES.md` records each exam-domain score and the sections to re-read for any under 70 percent - **evidence found**: "Chapter quiz: 10/10", domain 2 "Output Evaluation and Quality Control 6/6", the other four domains marked "not shown by the quiz", and "none (no questions missed)" in the re-read column. Note: the quiz page showed only domain 2; the four other domains have no score from this round, and nothing was below 70 percent.
- [ ] **Reflection:** `NOTES.md` ends with the three answers in your own words - **evidence found** (three bullets under "## Reflection", specific to this step: the Notepad/email/rendered shapes, the line-by-line check against 33 bullets, and section marks for every summary).
- [ ] Committed and pushed - **not yet** (expected: you commit after this check).

## 3. Not checked

- The five-payments hands-on (Notepad plain text, email paste, spreadsheet sort) was not re-done here; the learner confirmed on 2026-12-24 that it was done, and `NOTES.md` records it in the learner's words. The figures and the README answer key are compared above.
- The book's Check yourself quiz gave a domain score only for domain 2; domains 1, 3, 4, 5 and 6 were not shown by the quiz page.
- The optional ChatGPT repeat.
- As noted in Step 01, the fresh-chat tests were simulated in this OpenCode setup, where helper subagents can see repo files; the log/notes already treat that as a limitation for bare-model tests.

## 4. Your decisions

- [ ] Decide whether to read again the one must-read lesson, 0.2.3 A copy you can check (10/10 overall and nothing under 70 percent, so this is optional).
- [x] Decide whether the hands-on check of instruction 1 (Notepad code block, email paste, spreadsheet sort) was actually done: the learner confirmed on 2026-12-24 that it was done, so the `NOTES.md` line stands as written.
- [ ] Decide where the new rule line lives on your free-route setup: paste it with the Step 01 line and the A7 standing lines at the start of each new session, and keep it in `NOTES.md`.
- [ ] Review the changed files in GitHub Desktop (only `step-02-markdown/` should be new/changed; `work/step-check.md` was saved in the step folder), then commit with `step-02: one-page policy, checked` and push.
