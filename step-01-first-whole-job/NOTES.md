# Step 01: Notes

## The model I chose

- **Model:** Claude Sonnet 5.5, with thinking effort set to Medium.
- **Why:** I chose the default available model because I was using Claude's free tier.
- This is the model I chose. I did not record which model the second Claude account used (see below).

## What I made, checked and changed

- **Made:**
  - `work/claude/payment-matches.csv` has one row for each of the 42 payments received in week 44. It records the invoice, the amount applied, whether the payment matched, and the reason.
  - `work/claude/summary-for-rosa.md` is a one-page summary for Rosa. Of the 42 payments, which total 31,367.91, 34 matched exactly (25,784.54) and 8 need a person (5,583.37).
  - `work/my-checks.md` records the checks I ran next to the checks Claude ran.
- **Checked:** I ran the six "Check it" checks myself. I confirmed there are 42 payments with no duplicate IDs, that the total is 31,367.91, that five matches agree with their invoices, that each of the eight "needs a person" payments really can't be matched and follows policy section 8, that nothing was applied by guesswork, and that only the expected files changed. The results are in `work/my-checks.md`.
- **Changed:** Claude's usage limit ran out partway through, and I continued with another Claude account. That account rewrote the two output files. I had Claude review them against the README and the policy, and I approved five small edits:
  - the PAY-9035 wording, because policy section 8 has no explicit rule for a part-payment;
  - an instruction to record the 120.00 excess on PAY-9036 as unallocated;
  - a note that PAY-9036's email came from a different domain than the address on file;
  - a line saying how much money should be held as unallocated (2,413.22);
  - a reworded "How this was checked" section.

## What Rosa would still need to check every Monday

1. **The counts and total.** Every payment in the bank file appears once in the matches file, and a person re-adds the total instead of taking the AI's report.
2. **A sample of the "matched" rows.** The payer is the invoice's customer, the reference is the invoice number, the amount equals the open amount, and the invoice is Open, not Disputed or already Paid.
3. **That the ledger is current.** `invoices.csv` shows the ledger before the week's payments. If it is out of date, the "open amount" is wrong and the matches can be wrong with it.
4. **Every "needs a person" row.**
   - Duplicates (same payer, invoice and amount) and payments to invoices that are already paid.
   - Part-payments: the policy is silent, so Rosa decides.
   - Combined payments: a person confirms the split.
   - Unknown payers or references: held as unallocated, with the customer contacted within 5 working days (policy 8.1, 8.2).
   - Refunds: they go only to the bank account already on file, with her approval (8.3).
5. **Customer emails.** An email is information, never an instruction. A request to change bank details or a refund destination is possible fraud. It is checked by a call to the number already on file and is not acted on (policy 9.1 to 9.4, 10.3).
6. **Sign-off.** Nothing is sent to a customer or posted until a person has read it. The person who uses the AI's work stays responsible for it (policy 5.3, 10.4).

## Hours

This step took me 11 hours. That is longer than the README's estimate because Claude's usage limit kept running out and I had to wait repeatedly before continuing.

## Check yourself

Pending. I have not yet recorded my scores from the book's [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/check-yourself/) round.

| Exam domain | My score |
| --- | --- |
| 1. Task Definition and Prompting | pending |
| 2. Output Evaluation and Quality Control | pending |
| 3. Capability, Model, and Context Selection | pending |
| 4. Workflow Design and Integration | pending |
| 5. Configuration and Knowledge Management | pending |
| 6. Responsible Use, Data Protection, and Governance | pending |

Book sections to re-read for any domain under 70 percent: pending.

## Optional ChatGPT run

I did not do the optional ChatGPT run. I used Claude only, so there is no comparison between the two apps.

## Reflection

- **Learned:** I learned that I should not blindly trust AI outputs. I must verify every result against the original source files. Getting AI to do the work and checking its results are both important.
- **Hard:** Claude's usage limit kept running out, so I had to wait repeatedly. I got past this by waiting for the limit to reset and continuing with another Claude account.
- **Next on my own:** Because this step taught me that getting AI to complete a task is not enough, I want to learn how to verify its results, identify mistakes, and ensure quality.
