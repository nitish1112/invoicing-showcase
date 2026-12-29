# Invoice and payment management

**Next.js · NestJS · Prisma**

Finance staff need to distinguish what was quoted, what was billed and what has been paid. The application organizes those records into separate views.

## Product walkthrough

| Step | Area | User task |
| --- | --- | --- |
| 01 | Quotation | Review the initial cost estimate. |
| 02 | Invoice | Check the amount billed. |
| 03 | Payments and statements | Compare money received against the outstanding amount. |

## Example scenario

A fictional invoice totals 500 units. After a payment of 175, the balance is 325. A second payment of 325 should close the invoice while keeping both payments visible on the statement.

## Engineering discussion

A partial payment changes the outstanding balance. Keeping the original invoice amount visible makes it possible to reconcile the statement later.

---

**Nitish Kumar Singh** · [GitHub profile](https://github.com/nitish1112)

This showcase contains documentation only. Application source, operational records and access credentials are excluded.
