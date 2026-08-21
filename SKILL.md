---
name: reconcile-alibaba-receipts
description: Match Alibaba or ALIBABA.COM credit-card charges from PDF, XLSX, or CSV statements to authenticated Alibaba payment transactions, download the corresponding transaction receipts, capture supplier companies, and prepare a reimbursement evidence package. Use for monthly Alibaba expense reconciliation and missing-receipt retrieval.
---

# Reconcile Alibaba Receipts

Reconcile card charges to Alibaba payments using auditable evidence. Never infer a match from supplier contact alone and never perform a payment, refund, dispute, or order action.

## Required inputs

- One or more credit-card statements in PDF, XLSX, or CSV format.
- Access to the dedicated authenticated Alibaba browser profile.
- A case folder for source files, downloaded receipts, reconciliation output, and exceptions.

If a statement is password protected, stop and ask the user to provide an unlocked copy. Never request or store Alibaba passwords, card credentials, CVV, or OTP values.

## Workflow

1. Preserve every input statement unchanged in the case folder.
2. Extract rows whose merchant description indicates Alibaba or ALIBABA.COM. Keep the original row reference.
3. Normalize each candidate charge with bank, posting date, description, USD amount, IDR amount, card last four digits, and source file.
4. Use the dedicated Alibaba browser profile. Navigate to `https://myfinance.alibaba.com/buyer/wallet/transactionLocalization.html` and work from **Payments > All transactions**.
5. Search a window from 45 days before through 10 days after the card posting date. Capture candidate Transaction No., payment date, payment currency, Payment Amount, processing fee, status, supplier contact, and card last four digits when shown.
6. Apply the rules in `{baseDir}/references/matching-rules.md`. Do not download a receipt until there is one unique high-confidence candidate.
7. Request the receipt using the download path appropriate to the selection count. For one matched transaction, follow the exact human workflow below. Multiple selected transactions use the asynchronous ZIP path.
8. Read the matching PDF and capture seller company, buyer company, order number, order date, subtotal, shipping, Order Total, Processing Fee, Amount Paid, Amount Due, paid date, and card last four digits.
9. Validate the receipt equations and the one-to-one link to the card charge. Downgrade any failed validation to an exception.
10. Rename the validated PDF as `Alibaba receipt $XXX.XX - Supplier Company.pdf`, where `XXX.XX` is the card's total USD amount charged and `Supplier Company` is the legal seller company printed on the receipt. Always use two decimal places. Never use goods subtotal, Order Total, or supplier contact as substitutes.
11. Produce the reconciliation register and exception register described below. Never submit or send the package automatically; leave it for the user to review and give to finance.

## Receipt download decision

### One selected transaction — direct PDF

1. From **Payments > All Transactions**, locate the unique matched transaction.
2. In that transaction's **Action** column, activate **View Details**.
3. On the resulting transaction view, go to **Order Details**.
4. In the **Payment Details** area, activate **Download Receipt** exactly once.
5. Alibaba opens receipt preview mode. Take a fresh compact snapshot of the preview and activate its **Download** button.
6. Wait for the completed `.pdf` download and capture the browser-reported path. Allow up to 90 seconds before declaring the direct download unavailable.
7. Verify that the file begins with a PDF signature, can be parsed, and contains the expected Amount Paid or order/receipt number.
8. Move the validated PDF into `receipts/` and rename it to `Alibaba receipt $XXX.XX - Supplier Company.pdf`, using the total USD amount charged with exactly two decimal places and the legal seller company from the receipt. Example: `Alibaba receipt $205.98 - Shenzhen Runxinda Hardware Products Co., Ltd.pdf`.
9. Sanitize only the filename: replace `/`, `\\`, `:`, `*`, `?`, `\"`, `<`, `>`, and `|` with hyphens; collapse repeated spaces; remove leading or trailing spaces and periods; and limit the supplier-company segment to 100 characters. Preserve the full company name inside the reconciliation register.
10. Never overwrite an existing receipt. If that exact filename already exists and represents a different transaction, append ` - TransactionNo` before `.pdf` and record the collision in Notes.
11. If the receipt does not disclose a legal seller company, use `Supplier company unavailable` in the filename and classify the item as `MANUAL-ACTION-REQUIRED`; never substitute the supplier contact person's name.
12. If Alibaba redirects to a download-job page instead of receipt preview, switch to the asynchronous procedure below.

### Multiple selected transactions — asynchronous ZIP

1. Record the Transaction No., requested time, download-page tab ID, and initial job status.
2. After Alibaba redirects to its download page, take a fresh browser snapshot. Do not reuse references from the transaction page.
3. If the status is preparing, processing, queued, or equivalent, wait 30 seconds and refresh the same tab. Poll no more than 20 times. Report progress after every five polls so the run is visibly active.
4. When the job becomes downloadable, activate its download control once. Do not repeatedly create new download jobs for the same Transaction No.
5. Wait until the browser reports a completed `.zip` file and its size stops changing. Capture the actual download path.
6. Validate the archive with `unzip -t`. If validation fails, retain it in staging, mark `VALIDATION-FAILED`, and do not use its contents.
7. Extract the archive into a unique staging directory for that Transaction No. Never overwrite an existing validated receipt.
8. Inspect every extracted PDF. Select the receipt whose receipt/order data and Amount Paid correspond to the matched Alibaba transaction. If multiple PDFs remain plausible, mark `AMBIGUOUS`.
9. If the job is still not ready after 10 minutes, preserve its page/job details, mark `RECEIPT-NOT-AVAILABLE`, and continue to the next item or stop when processing a single-item test. Do not wait indefinitely.

## Browser efficiency

- Filter the transaction list by the narrowest useful payment-date range and exact USD amount before opening details.
- Use one compact interactive snapshot per page and act from its stable references. Take another snapshot only after navigation, a meaningful page change, or a stale-reference error.
- Do not take screenshots unless visual interpretation is necessary.
- Open Order Details as part of the required single-receipt path, but obtain the legal seller company from the downloaded receipt rather than inferring it from the page's supplier contact.
- Keep and reuse the same transaction-list tab. Close unnecessary order-detail or duplicate tabs after recording their evidence.
- Process and validate one receipt completely before moving to the next transaction.

## Matching policy

- Auto-match only when exactly one candidate satisfies all mandatory checks.
- Treat the receipt's **Amount Paid** as the card-matching value. Do not use Order Total for partial-payment receipts.
- Match USD within USD 0.01. Preserve the statement's IDR amount and calculate implied FX as `IDR / USD`; do not use IDR as the primary match when USD is present.
- Enforce one card row to one Alibaba payment and one Alibaba payment to one card row.
- If multiple candidates share an amount, use payment/posting date, card last four digits, Transaction No., and receipt data to disambiguate. If uniqueness is not proven, mark `AMBIGUOUS`.
- Never invent a Transaction No., supplier company, order number, fee, exchange rate, or receipt path.

## Required outputs

Create a case folder named `Alibaba_Reimbursement_YYYY-MM` containing:

- `source/` — unchanged statement files.
- `staging/` — downloaded ZIP files and temporary extraction folders, retained for audit until user review.
- `receipts/` — validated receipt PDFs.
- `Alibaba_Reconciliation_YYYY-MM.xlsx` or `.csv` — one row per Alibaba card charge.
- `Alibaba_Exceptions_YYYY-MM.xlsx` or `.csv` — missing, ambiguous, timing, or failed-validation items.

The reconciliation register must include bank, card posting date, original description, card USD, card IDR, implied FX, Transaction No., Alibaba payment date, supplier contact, supplier company, order number, goods/subtotal, shipping, processing fee, Order Total, Amount Paid, Amount Due, receipt filename, confidence, status, and notes.

Use these statuses only: `MATCHED-RECEIPT-DOWNLOADED`, `TIMING-NEXT-STATEMENT`, `MISSING-IN-ALIBABA-EXPORT`, `AMBIGUOUS`, `RECEIPT-NOT-AVAILABLE`, `VALIDATION-FAILED`, or `MANUAL-ACTION-REQUIRED`.

## Browser and safety handling

- Reuse the dedicated authenticated Alibaba profile; ask the user to handle login, CAPTCHA, and MFA manually.
- Use browser snapshots and stable element references. Refresh the snapshot after navigation or when a reference becomes stale.
- Stop if Alibaba presents payment, refund, dispute, account-security, or profile-change controls.
- Keep browser and VNC access loopback-only. Do not expose remote debugging or VNC ports publicly.
- Do not upload statements or receipts to third-party services.

## Completion report

Report total candidate card charges, matched receipts, unmatched items, ambiguous items, matched USD, matched IDR, and the output folder. State that finance review is required before reimbursement.
