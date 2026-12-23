# heleket-payment-statuses — status matrix for the Heleket invoice contract

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party legacy build, not Heleket's official API.

The legacy gateway this matrix was checked against is still online at [heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin). The matrix below collects every `payment_status` value the public Heleket pages define, marks which of them are final on this contract, and ties each row to the recorded webhook deliveries in [heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures) and [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive).

## Which statuses exist and which of them are final

The finality column follows the public Host-to-Host table, where the
provider marks each status final or not; "in the records" means the
value appears in one of the two exported delivery sets.

| `payment_status` | Final | Meaning | In the records |
| --- | --- | --- | --- |
| `wait` | no | invoice issued, nothing on the chain yet | yes — the open record |
| `process` | no | the payment is being processed | yes |
| `check` | no | waiting for the transaction to appear on the blockchain | yes |
| `confirm_check` | no | the transaction is visible on the chain; waiting for the required number of network confirmations | documented, not in the recorded sets |
| `wrong_amount_waiting` | no | the payer underpaid; additional payments are accepted until the invoice closes | yes — the underpayment path |
| `paid` | yes | the exact required amount was paid | yes |
| `paid_over` | yes | more than the required amount was paid | documented, not in the recorded sets |
| `wrong_amount` | yes | the customer paid less than required and the invoice closed | documented, not in the recorded sets |
| `fail` | yes | payment error (a failed payment) | yes — the dropped transaction |
| `cancel` | yes | the payment was cancelled; the customer did not pay | documented, not in the recorded sets |
| `system_fail` | yes | a system error occurred | documented, not in the recorded sets |
| `locked` | yes | funds are locked under the AML programme | documented, not in the recorded sets |

`wait` needs one footnote: the current public payment-statuses page no
longer lists it, the archived build answered with it, and the exported
records keep it — on a retired 2024-2025 contract that is a difference
to expect, not an error in the export.

Expiry is not a row in this table: the build carries expiry in the
`expired_at` field of the invoice, no delivery announces it, and the
open record with a passed `expired_at` stays `wait` with
`is_final: false`. A late payment still arrives as an ordinary final
`paid` — see [docs/dedup-traps.md](docs/dedup-traps.md).

## What is_final does and does not mean

- `is_final: true` means the payment process is over, not that it
  succeeded. A final `fail` and a final `paid` are both final.
- Success on this contract is one conjunction: `payment_status == "paid"`
  **and** `is_final: true`. Fulfilling on finality alone ships the item
  on a failed payment.
- A final `fail` can arrive with the `txid` absent — the chain
  transaction simply dropped. Absence of `txid` alone proves neither
  success nor failure.
- `merchant_amount` on an incoming payment is the amount credited after
  commission; the same-named field on the payout side is the debited
  amount. The two quantities must not be compared across sides.
- The payout side keeps its own status set (`process`, `check`, `paid`,
  `fail`, `cancel`, `system_fail`); the two sets must not be mixed when
  reading a record.

## Which dedupe traps the recorded deliveries show

- A resend of the same `event_id` with a raised `updated_at` verifies
  under a different `sign` — a differing signature is not tampering.
- A concurrent duplicate with a fresh `event_id` and the same final
  state passes event-id-only dedupe and fulfils the order twice; the
  fulfilment key is `order_id`, not the event.
- The documented resend endpoint re-sends deliveries for finalised
  statuses, so final-state duplicates are ordinary.
- Details and the crash-recovery rule are in
  [docs/dedup-traps.md](docs/dedup-traps.md).

## How should an agent treat a delivery

1. Verify `sign = md5(base64(json) + api_key)` first; drop or flag
   what does not verify.
2. Dedupe on `order_id` for fulfilment; treat `event_id` as a transport
   identity only.
3. Fulfil only on `payment_status == "paid"` with `is_final: true`;
   record a final `fail` and fulfil nothing.
4. Keep raw deliveries and rebuild the ledger from them, so a crash
   between the claim and the fulfilment replays to the same state.

`python replay.py` in
[heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures)
runs all four rules against the recorded delivery set and ends with
`Result: PASS`.

## Live Telegram bot

The same gateway also has a Telegram bot: **@getkickdrop_bot** — one free USDT spin a day
for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC). It is live, not an archive: the
bot issues the same invoice links this repo describes.
