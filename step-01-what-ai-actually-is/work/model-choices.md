# Step 01 model choices

Dated: 2026-12-23
App: OpenCode (models shown in my menu today: DeepSeek V4.1 Flash 1214 Free — low/high/max; Muse Ember 1.1 Free — minimal to max; SubQ Savant 1.4 Free — low/high/max; Flint 1.1 Free; Hy4 Flash Free; Iceman Free; Nemotron 3.5 Super VL Free; MiMo-V2.6-Flash Free; Nemotron 3.5 Lightning Free; Big Pickle)

| Copperleaf job | Model and effort I would choose | Why (my words) |
| --- | --- | --- |
| Matching payments | DeepSeek V4.1 Flash Free, low effort | It is a repeatable check against a list, so a fast cheap setting with code can do it, and I check the totals with the checker. |
| The month-end report | DeepSeek V4.1 Flash Free, high effort | It pulls many checked figures into one report, so I want it to take more care with the wording, and every number comes from the checked figures file. |
| Drafting a reminder | DeepSeek V4.1 Flash Free, low effort | It is a short message from an approved template, and a person reads and sends it anyway. |
| Summarising a customer email | DeepSeek V4.1 Flash Free, low effort | The email is short and in front of it, so the job is easy and needs no deep thinking. |
| A decision note for Amira | DeepSeek V4.1 Flash Free, max effort | It is a judgment from the policy that Amira decides on, so I want the strongest effort and quotes from the policy, and I still check every claim. |

## Tested

Settings tested: DeepSeek V4.1 Flash 1214 Free at **low** effort (the cheaper, faster setting) against **max** effort (the stronger one). Times were not recorded because the runs were sent in parallel.

| Job | Setting | Time | Right? | Sections right? | What it left out or added |
| --- | --- | --- | --- | --- | --- |
| Job A: C001 Open invoices count and total | low | not timed | Yes: 5, 10,211.79 | n/a | Added a "$" sign the file doesn't state; listed invoice numbers correctly. |
| Job A | max | not timed | Yes: 5, 10,211.79 | n/a | Added a "$" sign too; also noted amount_paid is 0.00 on all five. |
| Job B: Harbourline late payment, 3 lines from policy | low, run 1 | not timed | Yes: 60 days / 10% over limit, no deliveries on credit, Finance Manager decides | Right: 4.1, 4.2, 4.3, 4.4, 10.3, 2.1, word for word | Left out the 4.3 Owner-notification sentence, 3.5 (over-limit orders) and 2.4 (different terms). |
| Job B | low, run 2 | not timed | Yes, same rule; also said the email shows no days overdue or balance | Right: 4.1, 4.2, 4.3, 4.4, 1.3, 10.3 | Left out 2.1, 3.5, 2.4 and the 4.3 Owner sentence. |
| Job B | max | not timed | Yes, same rule plus extra related checks | Right: 10.3, 2.1, 2.4, 3.5, 4.1, 4.2, 4.3, 4.4, word for word | Left out nothing relevant; said the files don't state days overdue or the balance, so the 4.1 trigger can't be confirmed from them alone. |

## Which setting for which job

- **Jobs the cheaper setting is good enough for:** Job A (a count and total with code — the tool does the arithmetic and I check the total) and Job B at its basic level (same right rule and quotes). Also simple drafting like a reminder or summarising an email.
- **Jobs that need the stronger setting:** a decision note for Amira or a complex policy answer where several sections meet (Job B max caught 3.5, 2.4 and the 4.3 Owner-notification sentence that the low runs left out), and the month-end report.
- **What always picking the strongest would cost Copperleaf:** slower answers and heavier use of the usage limit, so fewer jobs get done; it is only worth it where being thorough matters, and even then every answer is checked.

