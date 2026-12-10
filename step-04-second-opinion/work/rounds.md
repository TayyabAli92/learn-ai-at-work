# Rounds

## Round 1

Reviewer note: this review was run in the same thread that wrote the draft, at the user's instruction, so it is less independent than a separate reviewer thread. The second opinion in the next stage matters more for that reason.

### Figures checked against figures.csv

Every figure was recomputed from the 43 rows of `step-02-three-deliverables/work/claude/figures.csv`. All match.

| Figure in the summary | Recomputed | Result |
| --- | ---: | --- |
| Total owed 40,048.40 (43 invoices) | 40,048.40 (43) | Confirmed |
| Not yet due 19,521.96 (25) | 19,521.96 (25) | Confirmed |
| 1 to 30 days 12,722.96 (12) | 12,722.96 (12) | Confirmed |
| 31 to 60 days 5,304.66 (4) | 5,304.66 (4) | Confirmed |
| 61 to 90 days 1,414.76 (1) | 1,414.76 (1) | Confirmed |
| Disputed 1,084.06 (1), 33 days past due | 1,084.06 (1), 33 days | Confirmed |
| Overdue in total 20,526.44 | 20,526.44 (18 invoices) | Confirmed |
| Three age bands 19,442.38 | 19,442.38 | Confirmed |
| Harbourline 10,211.79, five invoices, 5 to 72 days overdue | 10,211.79, five invoices, 5 to 72 days, all overdue | Confirmed |
| Harbourline "about half" of age-band overdue | 52.5 percent | Confirmed |
| Only invoice over 60 days is Harbourline's (72) | INV-4141 is the only one over 60 | Confirmed |
| Second-oldest is 58 days, past 45 | INV-4161, 58 days; only INV-4141 and INV-4161 are over 45 | Confirmed |
| Every other overdue invoice is 38 days or fewer | Largest remaining is 38 (Harbourline INV-4193) | Confirmed |

Policy statements checked against `copperleaf/policies/credit-and-collections-policy.md`: 30-day terms (2.1), the reminder steps at 7, 21, 35, 45 and 60 days (5.1), the hold triggers and what a hold means (4.1, 4.2), who lifts a hold (4.4), reminders stop for a disputed invoice but other invoices are still chased (6.2), and a person sends every customer message (5.3). All match. Version 4.0 effective 1 March 2026 matches the cover table.

### Grades

| # | Criterion | Grade |
| --- | --- | :---: |
| 1 | Total owed and overdue, by age band | 3 |
| 2 | Largest single exposure | 3 |
| 3 | What the credit policy does about late accounts | 3 |
| 4 | True to the figures and the policy | 2 |
| 5 | Nothing a bank would need explained | 2 |

**1. Total owed and overdue, by age band: 3.** The line "Customers owe Copperleaf **40,048.40** in total. Of that, **20,526.44** is overdue ... and **19,521.96** is not yet due" gives the total, the overdue amount and the not-yet-due amount in the first sentence, and the title carries the date. The table gives each band, the disputed invoice is on its own line, and the bands plus the disputed line plus not-yet-due add to the total. A small weakness stops it being cleaner: the table has no overdue subtotal row, so the 20,526.44 headline must be added up by the reader from four lines (the text does explain it).

**2. Largest single exposure: 3.** "**Harbourline Hotels Group owes 10,211.79** across five open invoices. This is the largest total balance of any customer, counting every open invoice whether due or not." It names the customer, gives the amount, says what the figure measures, and adds context ("All five invoices are past their due date, by between 5 and 72 days"). It has no comparison to a credit limit, which the guide allows as an alternative.

**3. What the credit policy does about late accounts: 3.** The five-step reminder list matches section 5.1, the hold is stated correctly, "Reminders stop for a disputed invoice until the dispute is settled, but other invoices on the same account are still chased" matches 6.2, and no superseded rule appears. It reaches 3 through "Harbourline's oldest invoice is 72 days overdue, which is past the 60-day trigger for a hold", which applies the policy to the books without claiming the hold has been placed. One small slip: the list says "**60 days:** the account is placed on hold" while section 4.1 says "more than 60 days overdue". The later sentence "past the 60-day trigger" blurs the same point.

**4. True to the figures and the policy: 2.** Every figure traces, the Sources line names both files, and precision is consistent. The disputed assumption is labelled next to the figure it affects ("It is shown on its own line, not in an age band, because the customer has raised a dispute"). It stops at 2 because of one clause in that same sentence that no source supports: "and the amount may change once it is settled". `figures.csv` shows only a Disputed status, and the policy says nothing about what a settlement does. If it stays, it would fail the fact check in `fact-check.md`, and criterion 4 would fall to 1.

**5. Nothing a bank would need explained: 2.** Terms are explained where they first appear ("overdue (past its due date and not fully paid)", "no new orders are delivered on credit", "Age bands count the days past the due date"), there are no contact names or bank details, and there is nothing about the AI. Three things hold it at 2. First, the Sources line gives repo paths (`step-02-three-deliverables/work/claude/figures.csv`) that mean nothing to a bank. Second, "This summary does not test the 10 percent over-limit trigger, because credit limits are outside the figures used here" is internal process talk, and a bank will read it as an unanswered question about whether the account is over its limit. Third, the "how safe" question is not answered near the top, so it misses the 3 layout test.

### The three changes that would most improve it

1. **Remove "and the amount may change once it is settled"** from the disputed-invoice paragraph, and say only what the files support: the customer disputes the invoice, it is 33 days past due, and reminders are paused. This protects criterion 4 from the fact check.
2. **Replace the over-limit sentence with something a bank can use.** Either add Harbourline's credit limit and say how its balance compares (this needs `copperleaf/customers.csv`, which the brief excluded, so the user must allow it), or state plainly that the over-limit test has not been done and say whether the hold has been placed or is still a proposal, if a source says so. This is also the only way to reach 3 on "how safe" for criterion 5.
3. **Tidy the bank-facing details.** Add an "Overdue total 20,526.44" subtotal row to the table. Change the "60 days" reminder step to "more than 60 days" to match section 4.1. Put a plain description beside each file in the Sources line (for example, "Copperleaf's open-invoice list as of 2 November 2026") so the bank is not faced with repo paths.

Stop test: criteria 4 and 5 are at 2, so every criterion is at least 2. The guide's stop rule is met, but fixing change 1 first is recommended before the second opinion.
