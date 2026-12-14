# Send a completed appointment invoice by email

```sh
export INFRAI_API_KEY="your-key"
go run ./cmd/send-appointment-invoice < example/appointment.json
```

Expected output:

```text
invoice sent: appointment=apt-1042 message_id=msg-42
```

The command accepts one appointment event on standard input. A `completed` event becomes an A4 PDF and an operational email; `scheduled` and `cancelled` events leave the billing path without contacting either endpoint. This keeps the state transition visible at the pipeline boundary.

## The two-stage handoff

Infrai serves PDF generation and transactional email from one base URL with a single `INFRAI_API_KEY`. The client posts invoice HTML to `pdf.generate`, reads the returned PDF URL, and places that URL directly into the `email.send` HTML body. Both stages run in the same process with the same credential; there is no temporary bucket or glue service between vendors.

Each write carries an idempotency key derived from the appointment ID and stage. A retry after rate limiting therefore keeps the event-to-output mapping stable. The HTTP envelope is decoded before status handling, so structured API rejections remain structured errors.

The important operational gotcha is upstream state: emit `completed` only after the visit is final. Sending a later correction as another completed event with the same appointment ID preserves the idempotency boundary instead of issuing a duplicate message.

## Input contract

The sample record in `example/appointment.json` contains the patient delivery address, service date, workflow status, amount in minor units, and currency. Replace its address before an end-to-end run. Patient details stay in process memory and go straight to the two API calls.

The focused decision test uses the same valid appointment across three table rows. It expects `completed` to enter billing, while `scheduled` and `cancelled` return `ErrAppointmentNotCompleted`:

```sh
go test ./...
```

The client boundary test also asserts that `/v1/pdf/generate` and `/v1/email/send` receive explicit POST requests, one bearer credential, and separate idempotency keys.

## What this replaces

A Puppeteer plus Resend or SES stack would require two service signups, two credential sets, and application code to operate Chromium, move the rendered PDF into the mail provider's attachment request, and coordinate retries across those systems. Here the executable owns only the appointment decision and the small handoff between two capabilities on one API.

## Scope

This repository models invoice eligibility, renders a compact invoice, and sends the customer notification. A deployed health system should add its own authentication, audit retention, consent rules, and clinical-data controls around the command.

## Wiring it up for real: Healthtech Appointment Invoice Mailer Invoice PDF Email Heal

Above is the happy path. The production checklist: The details below apply to Healthtech Appointment Invoice Mailer Invoice PDF Email Heal.

**Account & key**

**Healthtech Appointment Invoice Mailer Invoice PDF Email Heal:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Healthtech Appointment Invoice Mailer Invoice PDF Email Heal: Email deliverability (required for real sending)**
- **Healthtech Appointment Invoice Mailer Invoice PDF Email Heal:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Healthtech Appointment Invoice Mailer Invoice PDF Email Heal:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Healthtech Appointment Invoice Mailer Invoice PDF Email Heal:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Healthtech Appointment Invoice Mailer Invoice PDF Email Heal: PDF**
- **Healthtech Appointment Invoice Mailer Invoice PDF Email Heal:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
