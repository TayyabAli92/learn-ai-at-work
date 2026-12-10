# Step 04: Goal and grading guide

## Goal

Write a one-page summary for Copperleaf Supply's bank of what its customers owe, as of Monday 2 November 2026. Rosa will sign it, so every figure must be true to `step-02-three-deliverables/work/claude/figures.csv` and every policy statement true to `copperleaf/policies/credit-and-collections-policy.md`.

The bank should be able to read it alone, in two minutes, and understand it without asking anyone a question.

The summary must:
1. Give the total owed and how much of it is overdue, by age band.
2. Name the largest single exposure.
3. Say what the credit policy does about late accounts.
4. Contain only figures and claims that trace to those two files.
5. Contain nothing a bank would need explained.

## How to grade

Grade each criterion 1 (not yet), 2 (meets) or 3 (exceeds). Quote the line that earns or loses each grade.
A failed fact check outweighs any grade: if any figure or policy claim can't be traced, criterion 4 is 1, whatever the other grades say.
Stop when every criterion is at least 2, or after three rounds.

## Criteria

### 1. Total owed and overdue, by age band

| Grade | What it means |
| --- | --- |
| 1 | The total is missing or wrong, or overdue money isn't shown by age band, or bands are mixed up (for example, invoices not yet due counted as overdue). |
| 2 | States the total owed and the total overdue. Shows the overdue amount in each age band used in figures.csv. The bands add up to the overdue total, and overdue plus not yet due adds up to the total owed. Disputed invoices are shown separately and clearly labelled, not hidden inside a band. |
| 3 | As 2, and also shows each band as a share of the total, or says in one line how much is not yet due, so the bank sees the whole picture at a glance. The date the figures are as of is stated. |

### 2. Largest single exposure

| Grade | What it means |
| --- | --- |
| 1 | No exposure is named, or the wrong one is named, or "exposure" is left undefined so the bank can't tell what the figure measures. |
| 2 | Names the customer with the largest total balance (all open invoices, due or not yet due, as in the policy's definition of balance), states the amount, and says in a few words what the figure measures. |
| 3 | As 2, and also puts the amount in context, for example against that customer's credit limit in customers.csv, or by saying how much of it is overdue. |

### 3. What the credit policy does about late accounts

| Grade | What it means |
| --- | --- |
| 1 | Missing, vague ("we chase late payers"), or states a rule the policy doesn't contain, or uses a superseded rule from Appendix A (45-day terms, 90-day hold). |
| 2 | Correctly states what the current policy does as accounts get later: the reminder steps, the final notice, and the hold at more than 60 days overdue (also the 10 percent over-limit trigger). Says disputed invoices are not chased. Each statement matches the policy's section. |
| 3 | As 2, and also connects the policy to the actual books, saying which accounts meet a policy trigger today, based on figures.csv, without adding any claim the files can't support. |

### 4. True to the figures and the policy

| Grade | What it means |
| --- | --- |
| 1 | Any figure or policy claim is wrong, invented, rounded misleadingly, or can't be traced to figures.csv or the policy. |
| 2 | Every figure and claim traces to a named source. A "Sources" line names the files. Amounts add up and are shown to the same level of precision throughout. Nothing in the summary rests on an assumption that isn't labelled. |
| 3 | As 2, and an assumption that matters to the bank (for example, how disputed invoices are treated) is labelled in plain words next to the figure it affects. |

### 5. Nothing a bank would need explained

| Grade | What it means |
| --- | --- |
| 1 | Uses Copperleaf's internal shorthand or jargon without saying what it means (for example, "KSoR", "hold" without a meaning, customer IDs), or leaves the reader to work something out, or runs over one page. |
| 2 | Fits on one page. Every term is plain or explained in a few words where it first appears. The bank can read it without a call to Copperleaf. Contains no confidential data (no contact names or bank details) and no internal chatter about the AI or the process. |
| 3 | As 2, and is laid out so the answers to the bank's three questions (how much, how late, how safe) are found in the first few lines, and a table is used only where it makes the figures easier to read. |

## Notes for the reviewer

- Check every figure against figures.csv yourself. Don't take the writer's word for it.
- Check every policy statement against the section it comes from.
- Quote the line that earns or loses each grade, and list the three changes that would most improve the summary.
