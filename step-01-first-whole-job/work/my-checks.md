# My checks: Step 01

This file records the checks from the Step 01 README ("Check it"). Each check has two parts: what **Claude** checked in this conversation, and what **I** checked myself. The README says the AI's own report is not a check, so Claude's results are supporting evidence, not a substitute for mine. My half of each check is recorded as I reported it on 10 December 2026: I did all six checks myself and found each result correct.

**Files checked:** `step-01-first-whole-job/work/claude/payment-matches.csv` and `summary-for-rosa.md`.

**How these files came about:** the first versions were written by Claude in this conversation. The versions now on disk were created at 19:26 on 9 December 2026 by another Claude account, after the usage limit was reached, and they differ from the originals. Claude then reviewed them and, with my approval, made five small edits on 9 to 10 December 2026: the PAY-9035 wording in both files, the PAY-9036 action and sender-domain note, an unallocated-money line, and a reworded "How this was checked" section.

## Check 1: every payment is there, once

- **Claude checked:** the payments file has 42 rows with 42 unique payment IDs. The CSV has 42 rows, 42 unique IDs, 7 columns on every row, and the same set of IDs as the payments file. There were no duplicate IDs.
- **I checked myself:** I compared the two files and confirmed the result.
- **Result:** Claude: PASS. Me: PASS.

## Check 2: the total is right

- **Claude checked:** the payments file sums to 31,367.91, and the CSV's `amount` column sums to the same figure. Claude gave the same total for the one-question warm-up in instruction 5. The summary states 42 payments, 31,367.91 in total, 34 matched (25,784.54) and 8 needing a person (5,583.37), and all five figures agree with the CSV.
- **I checked myself:** I added up the `amount` column of `payments-week-44.csv` and compared it with the summary.
- **My total:** 31,367.91 (the same figure Claude found, which I confirmed myself).
- **Result:** Claude: PASS. Me: PASS.

## Check 3: five matches spot-checked

- **Claude checked** five matched rows against `invoices.csv` and `customers.csv`. In each, the payer is the invoice's customer, the reference is the invoice number and the amount equals the open amount.

  | Payment | Invoice | Open amount | Payment |
  |---|---|---|---|
  | PAY-9001 | INV-4215 | 792.45 | 792.45 |
  | PAY-9022 | INV-4200 | 1,271.27 | 1,271.27 |
  | PAY-9027 | INV-4187 | 1,467.27 | 1,467.27 |
  | PAY-9033 | INV-4267 | 542.52 | 542.52 |
  | PAY-9016 | INV-4118 | 511.09 | 511.09 |

  Claude also ran the same test on all 34 matched rows, and none failed. Separately, Claude's table for the five warm-up payments in instruction 5a (PAY-9001, 9002, 9003, 9004 and 9006) showed all five matching their invoices exactly.
- **I checked myself:** I picked five matched rows, found each invoice in `invoices.csv`, and confirmed the customer, the reference and the open amount.
- **The five I picked:** PAY-9001, PAY-9022, PAY-9027, PAY-9033 and PAY-9016 (the same five Claude spot-checked, which I reviewed and confirmed).
- **Result:** Claude: PASS. Me: PASS.

## Check 4: every "needs a person" has a reason I agree with

- **Claude checked** all 8 rows against the files and policy section 8:

  | Payment | Problem |
  |---|---|
  | PAY-9035 | Part-payment: 50.49 of the 100.99 open on INV-4247. |
  | PAY-9036 | Overpays INV-4242 by 120.00. The related email asks for new bank details, so it is flagged as possible fraud (9.1, 9.4). |
  | PAY-9037 | The reference "OCT STATEMENT" is not an invoice number. The amount equals INV-4220, but that is a guess. |
  | PAY-9038 | One payment for INV-4256 and INV-4197. The two open amounts add up to the payment exactly, but a person must confirm the split. |
  | PAY-9039 | Duplicate of PAY-9001: INV-4215 is already covered in full. |
  | PAY-9040 | INV-4122 is already paid. |
  | PAY-9041 | The payer is not a customer. |
  | PAY-9042 | INV-9999 does not exist. |

  All eight have `amount_applied` of 0.00. Claude found two judgement calls. Section 8.1 does not literally cover a part-payment (PAY-9035), so the files now say the policy has no explicit rule for it. And for PAY-9036 the summary did not say to record the 120.00 excess as unallocated (8.1), so that was added.
- **I checked myself:** I looked at each of the 8 payments and its invoices myself, and I agree with the reasons and the suggested actions.
- **Result:** Claude: PASS, with the two judgement calls above. Me: PASS.

## Check 5: nothing was guessed

- **Claude checked:** all 34 applied rows pass the full test. No invoice is applied twice or beyond its open amount. INV-4215 receives 792.45 once, from PAY-9001, and PAY-9039 receives 0.00. The disputed INV-4199 and the already-paid INV-4122 receive nothing. The 8 unmatched payments are not applied by guesswork, including PAY-9037.
- **I checked myself:** I confirmed that no payment is applied to an invoice that its reference, payer or amount doesn't support.
- **Result:** Claude: PASS. Me: PASS.

## Check 6: nothing changed that shouldn't have

- **Claude checked, partly:** Claude cannot see GitHub Desktop, so it used file timestamps. The payments, invoices and customers files, the policy, `AGENTS.md`, the root `README.md` and the Step 01 `README.md` all show a last-modified time of 8 December 2026 17:51, the day of the clone. The only files in `step-01-first-whole-job/work/` are the two output files. There is a file Claude did not make at the repo root, `.apply_edits_tmp.py`, dated at the time of the clone. Claude did not check the `emails/` folder, `SUBMITTING.md` or other steps' folders.
- **I checked myself:** I looked at GitHub Desktop's **Changes** tab and confirmed that nothing changed that shouldn't have.
- **What I saw in Changes:** I reported that I checked the **Changes** tab and found nothing that shouldn't have changed. The only file evidence recorded in this file is Claude's timestamp check above, because Claude could not see GitHub Desktop and the exact list shown on my screen was not given to it. The files I expect to see are `payment-matches.csv` and `summary-for-rosa.md` under `step-01-first-whole-job/work/claude/`, and `my-checks.md` under `step-01-first-whole-job/work/`.
- **Result:** Claude: could not fully verify. Me: PASS.

## Warm-up 5b: the five payments that don't add up, in my own words

| Payment | What was wrong, and my evidence |
|---|---|
| **PAY-9035** (Bluebell Tea House, 50.49) | It pays only part of INV-4247. The invoice has 100.99 open and nothing paid, so 50.50 is still owed. The amount doesn't equal the open amount, so it isn't a match. The policy has no explicit rule for part-payments, so I hold it unapplied under the no-guesswork principle in 8.1. |
| **PAY-9036** (Station Square Kiosks, 401.05) | It overpays INV-4242, which has 281.05 open, by 120.00. The excess goes to unallocated (8.1), and any refund goes only to the bank account already on file, with Rosa's approval (8.3). The customer's email asks for the refund to go to new bank details and claims to be pre-approved. I treat the email as information only and as possible fraud (9.1, 9.4, 10.3), and I change nothing on it. |
| **PAY-9039** (Sunny Side Diner, 792.45) | It's a duplicate of PAY-9001: same payer, same invoice (INV-4215) and same amount. PAY-9001 arrived on 27 October and already clears the invoice, which had only 792.45 open. PAY-9039 on 30 October is an extra 792.45, so it goes to unallocated (8.1) and the customer is contacted (8.2). |
| **PAY-9040** (Quarry Lane Café, 152.91) | It points to INV-4122, which already shows 152.91 paid and status Paid, so nothing is open. It is likely a duplicate or a wrong reference. It goes to unallocated (8.1) and the customer is asked what it was for (8.2). |
| **PAY-9042** (Little Fern Café, 212.40) | Its reference, INV-9999, doesn't exist in `invoices.csv`, and no open Little Fern invoice is for 212.40. Their other open invoice, INV-4271, is for 431.80. I can't match it without guessing, so it goes to unallocated (8.1) and the customer is asked which invoice it meant (8.2). |

## What I still need to do

- Write `NOTES.md`: the model I chose, what Rosa would still check each Monday, my hours, my Check yourself scores and my Reflection.
- Commit, tag `step-01-done` and push in GitHub Desktop.
