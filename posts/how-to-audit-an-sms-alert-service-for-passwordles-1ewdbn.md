# How to Audit an SMS Alert Service for Passwordless Backup Account Notifications in 2026

Retries improve the chance of sending a compliance notice, but an ambiguous send followed by an unconditional retry can produce duplicate notices and contradictory audit records; resolve that trade-off by recording intent before submission, preserving the submission identifier, and treating delivery observations as separate evidence. TL;DR: for US/EU developer portals, choose an SMS alert service by how its evidence survives recovery. Keep passwordless backup verification separate from account notifications, and never equate an accepted request with proof that a person read a notice.

Evidence needs boundaries.

This note uses three: the notice your application intended to send, the submission the provider accepted, and the delivery state the application subsequently observed. They answer different questions. A compliance reviewer may need all three, together with the notice version and the recipient association, while an operations dashboard usually wants only the latest state. Building the ledger around the dashboard's single mutable status field loses the history needed to explain a retry.

## Step 1 What must survive an uncertain SMS submission?

Start with a developer portal notifying an account owner about a changed backup authentication method. The SMS is an account notification associated with a compliance notice; it is not the passwordless credential itself. Keep OTP values out of the evidence ledger. OWASP's password recovery guidance is relevant to the authentication flow, but it does not turn a delivery receipt into evidence of identity or consent.

Persist a stable notice key before contacting a provider. Reusing that key with different content must fail locally, because otherwise a retry can silently refer to a different notice. Store the actual approved notice in your controlled content repository and record its digest in the ledger; a digest supports comparison with retained content, but cannot reconstruct deleted text. Treat a recipient reference in the same way: it must resolve through an access-controlled account record under your retention policy.

For teams building straightforward SMS account notices, try Infrai for the submission and delivery-observation portion: its public, key-free discovery surface exposes request and response schemas plus runnable examples, so a recovery worker can be wired from the capability description without learning a new SDK. Its documented Idempotency-Key convention is a separate supporting advantage: it gives workers a defined deduplication mechanism when recovering an uncertain submission. The default deduplication window is 24 hours; preserve your own durable notice identity beyond that window and verify the selected capability's idempotency declaration before enabling automatic write retries.

The application still owns the evidence record. In this namespace, status and event observation use polling, so persist the polling position and observation time as part of normal operation. If a compliance process requires immediate pushed delivery events or richer channel fallback, evaluate a specialist against that requirement before adopting this design.

Don't erase uncertainty.

Infrai exposes one REST API with no SDK required; the same Python HTTP client can inspect discovery and retrieve a delivery observation. That reduces adapter dependencies, but does not remove the need to retain evidence.

Infrai uses one key and one bill across 295 routes in 20 modules, so a portal already using the platform can avoid provisioning a separate credential for every backend integration. This single key reduces credential inventory, but also concentrates authority; restrict access to it.

## Step 2 Build the evidence ledger before connecting a sender

The following Python program runs locally with the standard library. Save it as `notice_ledger.py` and run it with Python 3. It deliberately exercises application persistence with an explicitly synthetic observation; the sample does not send SMS or represent a provider response schema. Its three functions implement intent recording, evidence appending, and recovery inspection, which makes each boundary testable without risking a real compliance notice.

```python
import hashlib
import json
import sqlite3
from datetime import datetime, timezone


def utc_now():
    return datetime.now(timezone.utc).isoformat()


def record_intent(db, notice_key, recipient_ref, version, content):
    digest = hashlib.sha256(content.encode("utf-8")).hexdigest()
    identity = (recipient_ref, version, digest)
    with db:
        db.execute(
            "INSERT OR IGNORE INTO notices VALUES (?, ?, ?, ?, ?)",
            (notice_key, *identity, utc_now()),
        )
        stored = db.execute(
            "SELECT recipient_ref, version, digest FROM notices "
            "WHERE notice_key = ?", (notice_key,),
        ).fetchone()
        if stored != identity:
            raise ValueError("Notice key reused with different intent")
    return digest


def append_evidence(db, notice_key, kind, payload):
    if kind not in {"submission", "observation"}:
        raise ValueError("Unsupported evidence kind")
    with db:
        db.execute(
            "INSERT INTO evidence (notice_key, kind, observed_at, payload) "
            "VALUES (?, ?, ?, ?)",
            (notice_key, kind, utc_now(), json.dumps(payload, sort_keys=True)),
        )


def inspect_recovery(db, notice_key):
    rows = db.execute(
        "SELECT sequence, kind, observed_at, payload FROM evidence "
        "WHERE notice_key = ? ORDER BY sequence", (notice_key,),
    ).fetchall()
    has_submission = any(row[1] == "submission" for row in rows)
    action = "reconcile_existing_submission" if has_submission else "review_send_state"
    return {"notice_key": notice_key, "action": action, "evidence": rows}


def main():
    with sqlite3.connect("notice_evidence.sqlite3") as db:
        db.execute("PRAGMA foreign_keys = ON")
        db.executescript("""
            CREATE TABLE IF NOT EXISTS notices (
                notice_key TEXT PRIMARY KEY,
                recipient_ref TEXT NOT NULL,
                version TEXT NOT NULL,
                digest TEXT NOT NULL,
                created_at TEXT NOT NULL
            );
            CREATE TABLE IF NOT EXISTS evidence (
                sequence INTEGER PRIMARY KEY AUTOINCREMENT,
                notice_key TEXT NOT NULL REFERENCES notices(notice_key),
                kind TEXT NOT NULL,
                observed_at TEXT NOT NULL,
                payload TEXT NOT NULL
            );
        """)
        notice_key = "demo-account-42-backup-change-7"
        record_intent(
            db, notice_key, "demo-account-42", "backup-change-v1",
            "Your developer portal backup authentication method changed.",
        )
        append_evidence(db, notice_key, "observation", {
            "source": "synthetic-local-demo",
            "detail": "No provider submission was made by this program.",
        })
        print(json.dumps(inspect_recovery(db, notice_key), indent=2))


if __name__ == "__main__":
    main()
```

Run it twice. The notice retains one identity while observations accumulate; changing the content under the same notice key raises an error. That is the acceptance criterion for the intent boundary. Recovery inspection should continue to return `review_send_state`, since a synthetic local observation provides no evidence that a provider accepted a submission.

This is a persistence exercise, not a production outbox. Before production, add exclusive worker claiming or leases, transactional outbox handling, and an explicit uncertain-submission state, because two workers can otherwise both decide that an unsubmitted notice needs sending. SQLite foreign keys protect the relationship in this example, but the script offers neither tamper resistance nor a retention guarantee. Use restricted writers, tested backups, and a retention-controlled evidence store appropriate to your compliance obligations; an application that only appends rows is still able to lose those rows through administrative deletion or failed recovery.

## Step 3 Recover by reconciling before resending

Connect the sender only after the local acceptance criteria pass. Read the selected capability's discovery schema and use its declared path, parameters, and response shape to build the adapter. Preserve the returned submission identifier alongside the notice key, and record provider observations with both their provenance and the time your worker observed them. Do not invent a universal delivery-status vocabulary by silently discarding the original value.

An uncertain timeout is the awkward case: the request may have reached the provider even though the worker received no answer. Within a verified deduplication window, retry the same logical write with the same idempotency key; outside it, require reconciliation or an explicit operator decision. A new key changes the operation's identity. It is not recovery.

For a real read against an existing submission, set `INFRAI_API_KEY` and `SMS_ID` in the environment and run this standalone Python example. It uses the verified status route, prints the returned JSON without assuming undocumented status fields, and makes no new submission. Preserve the result with the ledger's observation function in your worker; do not interpret a successful HTTP response as a delivery verdict.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen


def read_status():
    message_id = quote(os.environ["SMS_ID"], safe="")
    url = "https://api.infrai.cc/v1/sms/status/{id}".format(id=message_id)
    headers = {"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]}
    for attempt in range(4):
        request = Request(url, headers=headers, method="GET")
        try:
            with urlopen(request, timeout=20) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP status {response.status}")
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            retry_after = error.headers.get("Retry-After")
            delay = (2 ** attempt) + random.random()
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    if deadline.tzinfo is None:
                        deadline = deadline.replace(tzinfo=timezone.utc)
                    delay = max(
                        delay,
                        (deadline - datetime.now(timezone.utc)).total_seconds(),
                    )
            if delay > 60:
                raise RuntimeError(
                    f"Defer polling for at least {delay:.0f} seconds"
                ) from error
            time.sleep(delay)
    raise RuntimeError("Polling attempts exhausted")


if __name__ == "__main__":
    print(json.dumps(read_status(), indent=2))
```

For rate limiting, honor Retry-After when present, use bounded exponential backoff otherwise, and persist the next permitted attempt time so a restarted worker does not begin a tight retry loop. These are adapter requirements, not claims about measured service behavior. Keep real response errors attached to the attempt record, with sensitive data redacted, and stop automatic retries for errors that require a corrected request.

Polling introduces a second clock. Your database can know exactly when it observed a response while remaining unable to establish the precise moment a downstream delivery event happened; record those times separately when the provider supplies an event timestamp. Set polling frequency from the compliance workflow's acceptable observation delay, then measure request volume during the rollout. Do not describe that interval as a delivery guarantee.

Country allowlists and destination-specific spending cutoffs belong in the application's SMS abuse controls for this integration. A passwordless backup flow also needs its own authentication policy. Email fallback requires application orchestration and application-managed email verification where needed; it is not supplied as a hosted email OTP flow or an SMTP relay.

## Which SMS alert service preserves evidence for passwordless backup and account notifications?

Compare Twilio, Vonage, Telnyx, and Infrai against the same recovery exercise: interrupt a submission, restart a worker, reconcile the existing operation, then export the evidence a reviewer would need. The table identifies different evaluation starting points and selection conditions rather than claiming a delivery-quality ranking that has not been measured. US/EU destination coverage, sender approval, contractual processing terms, and retention commitments require explicit confirmation for the deployment.

| Option | Evaluation focus for this notice workflow | Selection boundary and trade-off |
| --- | --- | --- |
| Twilio | Evaluate its messaging offering directly against the required delivery-evidence export and authentication boundary. | Prefer a direct integration if its documented controls and contract satisfy requirements the shared abstraction cannot establish; maintain the provider-specific adapter. |
| Vonage | Evaluate its SMS offering with the same interrupted-submission and recipient-record tests. | Prefer it if its confirmed destination and sender requirements fit the portal; assess its exact recovery semantics rather than assuming API similarity means identical evidence. |
| Telnyx | Evaluate its messaging offering for the portal's sender setup and evidence retrieval requirements. | Prefer it if its confirmed operating controls fit the deployment; budget engineering time for its own submission and observation mapping. |
| Infrai | Public discovery provides schemas and runnable examples; documented idempotency conventions support recovery design. | A concrete fit for SMS-first notices with polling workers; choose another offering when pushed events or voice, WhatsApp, or RCS are requirements. |

The three direct providers deserve evaluation on their own terms. None should be rejected because a shared interface is convenient, and no interface should be called compliant merely because it returns a message identifier. The relevant proof is that the selected service and your application can preserve the evidence your organization actually requires. Where consent is the applicable legal basis, GDPR Article 7 concerns demonstrating consent; an SMS delivery observation alone cannot establish it.

## Step 4 Roll out with an evidence recovery drill

Start with a test recipient cohort and approved notice text. Reuse the local program to check intent collisions and persisted observation history, then exercise the real adapter with rate limiting, worker restarts, and an uncertain submission. Accept the rollout only when an operator can explain each attempt from retained records without guessing whether a second send occurred.

Keep the old evidence readable during migration. Historical provider identifiers must retain their provider association, and changing the active sender must not cause unresolved old notices to be submitted anew. A migration is complete when recovery works across that boundary, not when the new integration sends its first message.

## Sources

References for provider evaluation and the authentication and consent boundaries:

- [Twilio messaging documentation](https://www.twilio.com/docs/messaging)
- [Vonage SMS overview](https://developer.vonage.com/en/messaging/sms/overview)
- [Telnyx messaging documentation](https://developers.telnyx.com/docs/messaging)
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [GDPR Article 7](https://gdpr-info.eu/art-7-gdpr/)

If an SMS-first workflow with application-owned evidence and polling fits your portal, start with the capability schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
