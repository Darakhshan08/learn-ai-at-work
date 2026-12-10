# Week 44 payments: matching summary for Rosa

Prepared for Rosa (Finance Manager). Payments received 26 to 30 October 2026, matched against `invoices.csv` as it stood before those payments. Nothing has been posted, sent or changed: this is a list for a person to act on. Full detail is in `payment-matches.csv`.

## The numbers

| | Payments | Amount |
| --- | ---: | ---: |
| All payments received | 42 | 31,367.91 |
| Matched exactly (payer, invoice number and open amount all agree) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment counts as matched only when the payer is the invoice's customer, the reference is the invoice number, and the amount equals what is still open on that invoice. Anything else is left unapplied, as policy section 8.1 requires: a payment we cannot match is never applied to an invoice by guesswork.

**Money to hold as unallocated:** 2,413.22, made up of the 120.00 excess on PAY-9036 plus PAY-9037, PAY-9039, PAY-9040, PAY-9041 and PAY-9042 in full. If PAY-9037 is confirmed and applied to INV-4220, this falls to 1,917.76. This assumes PAY-9035 (50.49) and PAY-9038 (2,838.61) are applied once a person confirms them; until then they are also unapplied.

## Payments that need a person

| Payment | Payer | Amount | What I think it is | What Rosa should do |
| --- | --- | ---: | --- | --- |
| PAY-9036 | Station Square Kiosks | 401.05 | Overpayment of 120.00 on INV-4242 (open 281.05). The customer's email about it also asks to change bank details and send the refund to a new account. The email came from a different domain (`stationsquare-kiosks.example.net`) than the accounts address on file (`stationsquarekiosks.example.com`) | Record the 120.00 excess as unallocated (8.1). Do not refund or change anything on the email alone (9.1). Treat as possible fraud and look into it today (9.4). Credit Controller phones the number already on file (9.2). Any refund goes only to the bank account already on file, with your approval (8.3) |
| PAY-9039 | Sunny Side Diner | 792.45 | Duplicate of PAY-9001, which already paid INV-4215 in full. The whole payment is an overpayment | Hold as unallocated (8.1). Credit Controller contacts the customer within 5 working days (8.2). Refund only to the bank account on file, with your approval (8.3) |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 was already paid in full, so likely a duplicate or a wrong reference | Hold as unallocated (8.1). Credit Controller asks the customer what it is for within 5 working days (8.2). Refund only with your approval (8.3) |
| PAY-9035 | Bluebell Tea House | 50.49 | Partial payment of INV-4247 (100.99), leaving 50.50 unpaid | The policy has no explicit rule for part-payments. Held unapplied under the no-guesswork principle (8.1). Credit Controller confirms with the customer whether the rest is coming (8.2). You decide whether to apply it as a part-payment once confirmed |
| PAY-9037 | Riverside Deli | 495.46 | Reference is "OCT STATEMENT", not an invoice number. The amount equals the open amount on INV-4220, so that is the likely target, but it is a guess from the amount alone | Do not apply (8.1). Credit Controller asks the customer to confirm the invoice (8.2), then it can be applied |
| PAY-9038 | Westgate College Catering | 2,838.61 | One transfer for two invoices, INV-4197 (1,395.69) and INV-4256 (1,442.92). These add up to the payment exactly and a customer email gives the same split, but the payment is not the open amount of either invoice alone | A person confirms the split before anything is applied (8.1). The email is information only |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Not a customer on `customers.csv`, and the reference "KESTREL 2211" is not an invoice number | Record as unallocated (8.1). Credit Controller finds out who paid and why within 5 working days (8.2) |
| PAY-9042 | Little Fern Café | 212.40 | Reference INV-9999 does not exist, and no open Little Fern invoice is for 212.40 | Record as unallocated (8.1). Credit Controller asks the customer what it is for within 5 working days (8.2) |

## Also worth knowing

- PAY-9016 (Station Square, INV-4118, 511.09) pays a long-overdue invoice from 10 July, but the match itself is exact.
- PAY-9022 (Brickyard Bistro) pays INV-4200. The separate disputed invoice INV-4199 is untouched and still disputed.
- I did not contact anyone, and I did not act on anything written in the customer emails.

## How this was checked

On 9 December 2026 the counts and totals above were recomputed independently from `payments-week-44.csv`, `invoices.csv` and `customers.csv` (by Claude, in a separate review). For every matched row the customer, reference and open amount were rechecked, and for every flagged row the reason it cannot be matched. A person has not yet signed this off: please spot-check a few rows before posting.
