# See where a nonprofit agent loop stops

The rule here is straightforward: a finished donor receipt, volunteer reminder, or campaign report moves the loop forward; a failed delivery gets recorded once and that record pauses for human review. Infrai provides that error record over one plain REST call, so this service can stay small, skip an observability SDK, and keep the reporting pattern easy to read in regular TypeScript.

## Run the working path

```bash
npm install
export INFRAI_API_KEY=your_key_from_infrai
npm run example
```

This example sends a successful `campaign_report` input and prints:

```text
{ action: 'continue', recordId: 'report-week-04' }
```

Start the request-validated service with `npm start`, then send a completed task:

```bash
curl -X POST http://localhost:3000/agent/tasks \
  -H 'Content-Type: application/json' \
  -d '{"runId":"course-access-drive","kind":"donor_receipt","recordId":"receipt-101","attempt":0,"delivery":"sent"}'
```

The response is `{"action":"continue","recordId":"receipt-101"}`. The request body is strict: `runId`, `kind`, `recordId`, `attempt`, and `delivery` all go through Zod before the loop decides what to do next.

## The one gotcha worth teaching

An error API may return a useful rejection envelope with a 4xx status, so `src/infrai_errors.ts` parses `{ok,data,error,metadata}` before checking status and keeps the service's client-facing 4xx response intact. A 429 backs off exponentially, respects `Retry-After`, and retries the same `Idempotency-Key`; that means one failed agent step does not get applied twice just because reporting needed another attempt.

The failure fingerprint is intentionally `["nonprofit-agent", kind]`. That groups repeated attempts by the lesson an operator actually cares about, like all volunteer-reminder failures, while `context` keeps the run, record, and attempt details available for review.

## Check the business decision

```bash
npm test
npm run typecheck
```

The focused test gives `decideNextStep` a failed `volunteer_reminder` for `volunteer-42`. The expected outcome is `pause_for_review`, exactly one capture call, and a stable 64-character idempotency key; another test shows that a sent donor receipt keeps moving without calling the reporter.

This repo stops at the loop boundary. It models the decision and the error visibility, while the real receipt sender, reminder provider, and report generator still belong to the nonprofit app.

## Before you deploy: Nonprofit Agent Failure Tracker

This is the minimal version. Before you run it for real, the notes below apply to Nonprofit Agent Failure Tracker.

**Account & key**

**Nonprofit Agent Failure Tracker:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install across the stack. Full account & top-up guide: https://docs.infrai.cc.

**Nonprofit Agent Failure Tracker: Observability**
- **Nonprofit Agent Failure Tracker:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that use the same key.