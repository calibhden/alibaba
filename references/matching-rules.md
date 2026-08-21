# Alibaba receipt matching rules

## Mandatory high-confidence checks

A match is high confidence only when all applicable checks pass:

1. Card USD equals Alibaba Payment Amount and receipt Amount Paid within USD 0.01.
2. Alibaba status is completed or otherwise clearly settled.
3. Card posting date is no earlier than the Alibaba paid date and normally falls within 10 calendar days. Wider gaps require manual review.
4. Card last four digits agree whenever both sources show them.
5. The Alibaba Transaction No. is unique and has not been assigned to another card row.
6. The receipt validation equation passes.

Supplier contact, supplier company, order number, item description, and IDR amount are supporting evidence. They cannot compensate for a failed amount check.

## Receipt equations

- Full payment: `Amount Paid = Order Total + Processing Fee`.
- Partial payment: `Amount Paid + Amount Due = Order Total + Processing Fee`.
- If shipping is shown separately: `Order Total = Subtotal + Shipping - Discounts or Credits`.

Use the printed receipt amounts. Allow USD 0.01 for rounding.

## Confidence and action

| Confidence | Conditions | Action |
|---|---|---|
| High | One unique candidate; every mandatory check passes | Download, validate, and classify as matched |
| Medium | Amount matches but a date, card-last-four, or receipt check is unavailable | Do not finalize; send to manual review |
| Low | Amount mismatch, multiple unresolved candidates, missing Transaction No., or failed equation | Do not download as final evidence; record exception |

## Timing logic

- Alibaba payment exists but is absent from supplied statements: `TIMING-NEXT-STATEMENT`.
- Card charge exists but is outside the available Alibaba transaction range: `MISSING-IN-ALIBABA-EXPORT` and expand the portal date range.
- Recheck timing items in the next statement cycle; never silently carry them as matched.

## Partial-payment example

For an Order Total of USD 2,217.60, Processing Fee of USD 20.04, Amount Paid of USD 690.04, and Amount Due of USD 1,547.60:

`690.04 + 1,547.60 = 2,217.60 + 20.04 = 2,237.64`

The credit-card match value is USD 690.04, not USD 2,217.60 or USD 2,237.64.

## Exception notes

Every exception must state:

- what was found;
- which check failed or was unavailable;
- the next required action;
- the source statement and original row reference.
