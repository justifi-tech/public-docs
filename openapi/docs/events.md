Our event publishing system allows you to subscribe to certain events on the JustiFi platform.
Once subscribed, your application will be notified anytime those events occur, so you can react
accordingly in real time. You can receive events via webhooks. See the [Webhook Delivery section](https://docs.justifi.tech/api-spec#tag/Webhook-Delivery) for more details.

We will publish the following events:

- payment.created
- payment.succeeded
- payment.failed
- payment.pending
- payment.authorized
- payment.captured
- payment.canceled
- payment.refunded
- payment.refund.updated
- payment.dispute.created
- payment.dispute.closed
- payment.dispute.funds_returned
- payment.dispute.forfeited
- payment.dispute.submitted
- payment.dispute.pre_arbitration_received
- payment.dispute_evidence.created
- payment.dispute_evidence.uploaded
- payment_method.created
- payment_method.updated
- payment_method.bin_mapped
- payment_method.card_present_payment_method_imported
- payment_intent.attached
- payment_intent.created
- payment_intent.requires_capture
- payment_intent.succeeded
- payout.bank_account.activated
- payout.created
- payout.paid
- payout.failed
- proceeds.payout.created
- payout_hold.created
- payout_hold.updated
- sub_account.updated
- application_fee_rate.created
- application_fee_rate.updated
- business.created
- business.updated
- identity.created
- identity.updated
- address.created
- address.updated
- document.created
- document.uploaded
- bank_account.created
- checkout.created
- checkout.updated
- checkout.completed
- checkout.completion.succeeded
- checkout.completion.failed
- checkout.completion.processing
- checkout.refunded
- account.payment_setting.updated
- account.payout_setting.updated
- terminal_order.created
- terminal_order.updated
- report.scheduled
- report.processing
- report.completed
- report.failed
- report.canceled
- forwarding_request.completed
- forwarding_request.failed

Payables events (`payables.*`) are listed under [Payables Events](https://docs.justifi.tech/api-spec#tag/Payables-Events).
