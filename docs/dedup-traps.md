# Duplicate-delivery traps and the expiry path

Two behaviours of the webhook side that the status matrix in the README
does not capture on its own. Both are recorded in real deliveries: the
delivery set in
[heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures)
carries both, and the larger archive export has its own event-by-event
walkthrough in
[docs/webhook-events.md](https://github.com/turnazeynep081/heleket-invoice-archive/blob/main/docs/webhook-events.md)
of [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive).
Nothing below contradicts that walkthrough; the rules are the same, the
records are different.

## The duplicate traps

- A resend of the same `event_id` arrives with a raised `updated_at`,
  so its `sign` differs from the first copy while both verify. A
  verifier that treats a differing signature as tampering will drop a
  legitimate resend.
- A concurrent duplicate arrives with a fresh `event_id` and the same
  final state. Deduplication on `event_id` alone survives the resend
  and fails the duplicate: the order fulfils twice. The fulfilment key
  has to be `order_id`, not the event.
- The documented resend endpoint re-sends deliveries for finalised
  statuses to the previously specified `url_callback`, so final-state
  duplicates are an ordinary occurrence, not an anomaly.
- Losing in-memory state after a crash is safe only if the ledger can
  be rebuilt from the source deliveries: processing the whole stream
  from scratch must end at the same ledger rows, otherwise a crash
  between the claim and the fulfilment turns into a double delivery.

## The expiry path

- Expiry on this contract is a field on the invoice (`expired_at`), not
  a status of its own: no webhook delivery carries an "expired" state on
  the archived build. The delivery set holds an invoice whose
  `expired_at` had already passed at export while the record stayed
  `wait` with `is_final: false`.
- A payment that arrives after expiry is not lost. The public FAQ of
  the current product answers this directly — the payment is credited
  once the required network confirmations are in — and on this contract
  such a late payment lands as an ordinary final `paid` delivery, which
  is exactly why a worker must not treat "invoice is past `expired_at`"
  as "nothing else will arrive".
- The payout side keeps its own status set (`process`, `check`, `paid`,
  `fail`, `cancel`, `system_fail`); mixing it with `payment_status` of
  the invoice side is the easiest way to misread a record.
