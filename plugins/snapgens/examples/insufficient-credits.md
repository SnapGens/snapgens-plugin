# Example: not enough credits

> Illustrative transcript (made up for this guide, not a real session). Values in angle brackets come from live tool output at run time; no
> pack, price or balance here is real.

The user approved a quote on the web.

**Assistant** calls `submit_generation` with `quote_id: <quote_id>`, `idempotency_key: <key for this quote>`,
`max_credits: <max_credits>`.

Result (`isError: true`):

```text
code: INSUFFICIENT_CREDITS
message: Not enough available credits for this quote.
retryable: false
next_action: Buy credits, then submit the same quote again before it expires.
trace_id: <trace_id>
```

**Assistant** calls `get_account`: `available_credits: <available_credits>`, `held_credits: <held_credits>`,
`paid_submission_enabled: true`.

**Assistant:**

> Nothing was charged. This quote needs up to <max_credits> credits and your available balance is
> <available_credits>. If you want to add credits, tell me which pack you want and I'll get you a checkout link;
> you pay in your browser. The quote stays valid until <expires_at>.

**User:** Get me a link for `<pack the user picked from the options the tool offers>`.

**Assistant** calls `get_checkout_link` with that `pack_id`. Result: `checkout_url: <checkout_url>`, `status: pending`.

**Assistant:**

> Here is your checkout page: <checkout_url> (it shows the pack's price; I can't see or set prices).
> Tell me when you're done and I'll check your balance.

**User:** Paid.

**Assistant** calls `get_account` and sees `available_credits` is now at least the quote's `max_credits`. It then calls
`submit_generation` again with the **same** `quote_id`, the **same** `idempotency_key` and the **same**
`max_credits`, and continues as in [create-image](create-image.md).

If `get_account` still shows too few credits, the assistant says so and does not submit. If the quote expired in the
meantime, it follows [quote-expired](quote-expired.md).

What the assistant must not do here:
- recommend or price a pack itself;
- say the payment went through before `get_account` shows it;
- lower `max_credits` or switch to a cheaper model without asking (a cheaper model is a new quote).
