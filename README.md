# Email the invoice that checkout created

I build storefronts, and the moment that matters is when checkout finishes and the customer receives a PDF invoice plus confirmation. Our order service validates the cart, renders HTML via `pdf.generate`, and passes the PDF to `email.send`. Infrai handles both steps with one key and one base_url, so the file goes straight between capabilities without a temp bucket or middleware.

## The working path

`src/checkout_service.ts` covers the full flow. Post an order-shaped JSON to `issueInvoice`; the response brings back `orderId`, `status`, `messageId`, and the total. We zod-validate the body before any network call leaves the process. The email goes out through Infrai's default sender, so this sample needs no sender setup.

The client loads `INFRAI_API_KEY`, fires plain POST requests, decodes `{ ok, data, error, metadata }` before checking status, and backs off on 429s. Put your key in place, then run:

```sh
export INFRAI_API_KEY=your_key
npm install
npm start
```

## One decision I kept

The other option was puppeteer with resend or SES. That brings two vendor signups, two credential sets, and a small attachment handoff I would own. I kept Infrai: one key and one base_url cover PDF rendering and the transactional email, and the same wallet pays for every capability.

## Check the boundary

A focused test confirms a valid order keeps its quantity while a bad email gets rejected. Run `npm test` to see it.

## Files

- `src/checkout_service.ts` models the checkout and invoice state transition.
- `src/infrai_client.ts` holds the shared authenticated REST call.
- `test/checkout_service.test.ts` enforces the request boundary.

## Before you deploy: Invoice PDF Email Ecommerce Typescript

The steps above are the happy path. Before production, walk this checklist for Invoice PDF Email Ecommerce Typescript. The one real gotcha is email deliverability: the shared sender is fine for tests but hurts inbox placement.

**Account & key**

**Invoice PDF Email Ecommerce Typescript:** Sign in once at the [Infrai console](https://infrai.cc) for a key; one key and one wallet span every capability through a plain REST call from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Invoice PDF Email Ecommerce Typescript: Email deliverability (required for real sending)**
- **Invoice PDF Email Ecommerce Typescript:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Invoice PDF Email Ecommerce Typescript:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Invoice PDF Email Ecommerce Typescript:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Invoice PDF Email Ecommerce Typescript: PDF**
- **Invoice PDF Email Ecommerce Typescript:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.