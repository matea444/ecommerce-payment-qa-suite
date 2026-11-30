# BUG-001: Double Refund Allowed Exceeding Original Transaction Amount

- **Severity:** Critical
- **Priority:** High
- **Status:** Open
- **Module:** Payment Gateway / Refunds API (`POST /api/v1/refunds`)
- **Environment:** Staging (`https://postman-echo.com/post` / Payment Gateway Staging)
- **Reported By:** Matea Karalieva

## Summary
The payment refund endpoint accepts consecutive refund requests for the same `order_id` without checking cumulative refunded funds, allowing the total refunded amount to exceed the original authorized charge.

## Preconditions
1. A valid order exists (`order_id: ORD-2026-101`) with an `APPROVED` card payment of `2450.00 MKD`.
2. User is authenticated with a valid `Bearer` token.

## Steps to Reproduce
1. Send a `POST` request to `/api/v1/refunds` with `order_id: "ORD-2026-101"`, `original_amount: 2450.00`, and `refund_amount: 1500.00` (`refund_type: "PARTIAL"`).
2. Observe `200 OK` and `1500.00 MKD` refunded.
3. Send a second `POST` request to `/api/v1/refunds` for the same `order_id: "ORD-2026-101"` with `refund_amount: 1500.00`.

## Expected Result
- The second refund request is rejected (`400 Bad Request` or `422 Unprocessable Entity`) because cumulative refunds (`3000.00 MKD`) would exceed the original transaction amount (`2450.00 MKD`).

## Actual Result
- The second refund is accepted with `200 OK`, bringing total refunded funds to `3000.00 MKD` on a `2450.00 MKD` payment (`+550.00 MKD` discrepancy).

## Impact & Risk
- **Financial Loss:** Direct monetary loss and settlement mismatch.
- **Data Integrity:** Refund total exceeds original transaction amount.
