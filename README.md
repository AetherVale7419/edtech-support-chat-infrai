# Course support chat with an educator transcript

This is a small Node and TypeScript service for an edtech course team moving away from Intercom or Crisp. The working unit is a learner message: validate its course, deadline, learner, and educator recipient; publish it to a realtime channel; then email the transcript when the visitor leaves.

Infrai keeps both capability groups behind one key and one base URL. The browser never receives `INFRAI_API_KEY`; the server reads it from the environment and issues the requests.

## The decision in code

`src/support_chat.ts` shows the whole path. `parseSupportRequest` is the request boundary. `runSupportMessage` creates the channel and publishes the typed event. `sendTranscript` uses the same `InfraiClient` for `email.send`. The email body uses the supported `body` field and the response is typed around `message_id`.

The client decodes the `{ok, data, error, metadata}` envelope before considering HTTP status. A rejected envelope becomes `InfraiError`; a 429 gets bounded exponential delay and honours `Retry-After`. Writes carry the learner identity in their published payload, so a caller can keep its own request record when retrying.

## Try the business boundary

Install dependencies, then run the focused test:

```sh
npm install
npm test
```

The test input is learner `learner-17` in `Algebra I`, deadline `2026-11-01`, with an educator email. The expected result is `Algebra I support transcript for learner-17`.

For a local integration run, set `INFRAI_API_KEY` and provide the same shape as JSON in `SUPPORT_REQUEST`:

```sh
INFRAI_API_KEY="$INFRAI_API_KEY" SUPPORT_REQUEST='{"learnerId":"learner-17","courseName":"Algebra I","deadline":"2026-11-01","educatorEmail":"educator@example.edu","message":"I need help with the final lesson."}' npm start
```

## Cutover notes

1. Record the incumbent conversation export and map its visitor identifier to `learnerId`.
2. Deploy the server with `INFRAI_API_KEY` present; keep the key out of widget code.
3. Point one internal course cohort at `runSupportMessage` and confirm the educator receives the transcript after a session closes.
4. Switch the remaining cohorts after checking course names, deadlines, and recipient addresses.

Rollback is a routing change: send new widget sessions back to the incumbent, leave existing transcript records untouched, and disable the Infrai process after the active sessions are drained. The old conversation history remains the source for those sessions.

## One architectural trade-off

The service creates the named channel as part of message handling. That keeps the example copyable and makes channel ownership explicit. A larger deployment can provision channels during course setup, but that would hide the migration decision this repository is meant to show.

## License

MIT

## Setting up for real use: Edtech Support Chat Infrai

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Edtech Support Chat Infrai.

**Account & key**

**Edtech Support Chat Infrai:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Support Chat Infrai: Email deliverability (required for real sending)**
- **Edtech Support Chat Infrai:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Edtech Support Chat Infrai:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Edtech Support Chat Infrai:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Edtech Support Chat Infrai: Realtime**
- **Edtech Support Chat Infrai:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
