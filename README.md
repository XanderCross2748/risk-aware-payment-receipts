# Risk-aware payment receipt images

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run dev
# in another terminal
npm run demo
```

This request handles a single payment event. The service validates the payload, decides `approve` or `review`, generates a receipt image, saves the PNG under `receipts/`, and writes a short audit notification next to it. Infrai keeps the image step and notification write behind one OpenAI-compatible `baseURL` with a single `INFRAI_API_KEY`.

## The request boundary

`POST /payment-events` takes a UUID `requestId`, payment reference, pseudonymous account reference, amount in minor units, currency, merchant, timestamp, and `crossBorder`. That same `requestId` is used to name the stored record and is sent as the idempotency key. If you replay it, you get the existing record back.

The example intentionally leaves names, card data, and health data out of model prompts. `accountRef` is part of the validated event, but it is not sent for image or notification generation. Generated files stay local, so retention and access control remain with the service operator.

Expected demo result: the `125000` USD event is marked `review` with `high_amount`, a PNG path, and an audit notification. You can see the handoff in `processPaymentReceipt`: the deterministic decision feeds both `images.generations` and `chat.completions`, then both outputs are written into one receipt record.

## Verify the decision

```bash
npm test
npm run typecheck
```

This focused test sends a `125000` minor-unit cross-border payment. It expects `review` with the ordered reasons `high_amount` and `cross_border`. No API call is needed for this policy check.

## One operational gotcha

Treat `requestId` as durable payment data. Generate it before the first attempt, then reuse it on retry. If you change it, you create a new receipt record. That's only correct when it's actually a different processing request.

This repo is a runnable boundary example. It is not a ledger or an authorization system. When you wire it into a regulated service, replace the local `receipts/` directory with storage that follows your own encryption, retention, and access policy.

## License

MIT

## Wiring it up for real: Risk Aware Payment Receipts

The snippet above is kept copy-paste simple. Before shipping, there are a few **required** steps. The details below apply to Risk Aware Payment Receipts.

**Account & key**

**Risk Aware Payment Receipts:** Get a key at the [Infrai console](https://infrai.cc). You get one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Risk Aware Payment Receipts: AI calls & cost**
- **Risk Aware Payment Receipts:** AI is OpenAI-compatible, so keep your OpenAI client and just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need that control.
- **Risk Aware Payment Receipts:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; use the cheapest model that does the job and keep an eye on `GET /v1/account/usage`.