# Code review: `noa/refund`

- `js/refund.js:8` refunds 90% of the ticket price **and** the service fee, despite the comment saying the fee is not refundable. The refund tests fail: one ticket returns 325.8 instead of 315; two return 651.6 instead of 630. Refund 90% of `TICKET_PRICE` only.
- `node tests/run.js` also reports two unrelated failures in `format.test.js` (`₪0.00` instead of the expected prices); those are present on the base branch and are not caused by Noa's refund changes.

No changes were made to `noa/refund`.
