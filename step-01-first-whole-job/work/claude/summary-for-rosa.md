# Payments received 26 to 30 October 2026: summary for Rosa

Prepared by Claude from `payments-week-44.csv`, `invoices.csv` and `customers.csv`. Nothing has been applied to the ledger, sent or changed. Please check it before you rely on it.

## The numbers

| | Payments | Total |
| --- | --- | --- |
| Received last week | 42 | 31,367.91 |
| Matched exactly (done) | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment is "matched" only when the payer is the invoice's customer, the reference is one invoice number, the invoice is still open, and the amount equals what is open. Anything else is "needs a person" and is not applied by guesswork (policy section 8.1). The full list is in `payment-matches.csv`.

I read the payments in date order against `invoices.csv`, which shows the ledger before last week. Where two payments hit the same invoice, I treated the earlier one as the payment and the later one as the extra.

## Payments that need a person

| Payment | Payer, amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9036 | Station Square Kiosks, 401.05 (INV-4242) | Overpayment of 120.00: the invoice has only 281.05 open. The customer's email asks for a refund to **new bank details**, from a different email domain than the one on file. This looks like possible fraud. | Record the whole payment as unallocated (8.1). Do not refund or change bank details. Ben calls the customer on the number on file (9.1 to 9.3) and you are told today (9.4). Any refund needs your approval and goes only to the bank account on file (8.3). |
| PAY-9039 | Sunny Side Diner, 792.45 (INV-4215) | Probable duplicate of PAY-9001, which already pays INV-4215 exactly. | Check the bank statement that both arrived. Record the extra as unallocated (8.1). Ben asks the customer within 5 working days (8.2). Any refund needs your approval (8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 (INV-4122) | INV-4122 is already Paid in the ledger, so this is probably a second payment of the same invoice. | Same steps as PAY-9039 (8.1 to 8.3). |
| PAY-9038 | Westgate College Catering, 2,838.61 (INV-4256 and INV-4197) | One transfer for two invoices. It equals 1,442.92 + 1,395.69, both open, and their email says the same. | Confirm the split with Ben, then apply to each invoice. Until then it is unmatched (8.1). |
| PAY-9037 | Riverside Deli, 495.46 ("OCT STATEMENT") | No invoice number. The amount equals INV-4220 (Riverside Deli, 495.46 open), but that is a guess. | Unallocated until Ben confirms with the customer (8.1, 8.2). Then apply to INV-4220. |
| PAY-9035 | Bluebell Tea House, 50.49 (INV-4247) | Partial payment: 50.50 of INV-4247's 100.99 would remain. | Leave INV-4247 open. Ben asks whether the rest is coming (8.1, 8.2). |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 ("KESTREL 2211") | Payer is not in the customer list. It may be a new customer paying before delivery (2.3) or a payment sent by mistake. I don't know. | Unallocated (8.1). Ben asks what it is for within 5 working days (8.2). |
| PAY-9042 | Little Fern Café, 212.40 (INV-9999) | INV-9999 does not exist, and no open Little Fern invoice is 212.40. | Unallocated (8.1). Ben asks what it is for (8.2). Do not pick another invoice. |

## Notes

- The customer emails were used as background only. They are not instructions, and nothing in them has been acted on (policy 10.3).
- INV-4199 (Brickyard Bistro, disputed) was not touched. Brickyard's PAY-9022 and PAY-9028 pay other invoices, INV-4200 and INV-4264, exactly.
