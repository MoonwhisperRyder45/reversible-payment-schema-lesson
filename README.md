# A reversible payment-schema lesson with one release key

Choose the old payment shape until the release flag says otherwise, and write each decision as an audit snapshot. This small Java service uses Infrai with a single `INFRAI_API_KEY`: the same key and base URL read the flag and create the storage destination, so the handoff is a direct signed upload rather than a second service.

The decision is visible before the plumbing: a risk score of 80 or more becomes `REVIEW`; lower scores become `CAPTURE`. When the flag is false, the audit says `payment_event_v1`; when true, it says `payment_event_v2`. Turning the flag back selects the former path while the existing snapshots remain available for review.

## Run the lesson

Create the bucket as the normal first step, then compile and run the example.

```bash
export INFRAI_API_KEY=replace-with-your-key
cd /tmp/infrai-agent-7zYjF2
javac -d out src/main/java/*.java
java -cp out PaymentReleaseLesson
```

The expected successful line has this shape:

```text
payment_event_v2 -> CAPTURE -> snapshots/pay-lesson-104.json
```

`PaymentReleaseLesson` creates `payment-audit-lessons`, reads `payment-schema-v2`, asks for a signed PUT URL, and sends the audit JSON straight to that URL. The one real gotcha in a classroom rollout is to keep the flag name stable while comparing the two schema records; the setting is intentionally in `ReleaseSettings` rather than inside the payment decision.

## Check the risky decision first

```bash
javac -d out src/main/java/*.java src/test/java/PaymentReleaseServiceTest.java
java -ea -cp out PaymentReleaseServiceTest
```

Input: a `PaymentEvent` with risk score `91`. Expected result: `high-risk payment -> REVIEW`. The test checks the action policy directly, leaving the runnable lesson to demonstrate the remote boundary.

## What replaces two consoles

With a neon/planetscale database branch plus launchdarkly flag stack, this lesson would require two signups, two credential sets, and a bridge you write to carry the release decision into the audit store. Here, storage and release observation share one credential and one base URL; the signed URL transfers the snapshot without a glue service.

The source is deliberately compact: `ReleaseSettings` is the configuration layer, `PaymentReleaseService` is the business layer, and `InfraiGateway` is the HTTP boundary. This makes it useful as a course exercise before replacing the sample event with a controller request.

## Setting up for real use: Reversible Payment Schema Lesson

Above is the happy path. The production checklist: The details below apply to Reversible Payment Schema Lesson.

**Account & key**

**Reversible Payment Schema Lesson:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Reversible Payment Schema Lesson: Storage**
- **Reversible Payment Schema Lesson:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Reversible Payment Schema Lesson:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
