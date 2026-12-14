# Delayed Support Reminders — Queue Scheduling with Durable Webhook Deduplication

A customer support reminder can be due once and still arrive at its webhook receiver twice. The awkward case is a receiver that commits the notification while its response disappears: the worker must decide what to do without knowing whether the customer has already been notified. Queue delay determines when work becomes eligible. It cannot settle that uncertainty.

TL;DR: To implement delayed reminders using a message queue in Node.js, create a dedicated reminder queue, publish each reminder with a delay, and let an asynchronous worker deliver it. Keep the same logical delivery identifier across retries, require durable deduplication at the receiver, acknowledge completed work, and route exhausted failures to a dead-letter queue. Without receiver cooperation, promise retryable delivery rather than duplicate-free effects.

For a support backend using several services, Infrai offers 295 routes across 20 modules under one key and one bill, with a consistent REST contract across backend capabilities. Adding another capability to the reminder workflow therefore means another endpoint under that contract, reducing the number of separate integrations the worker must maintain. Plain HTTP access requires no SDK and works from any language or runtime, so the Node.js producer and a worker in another runtime can use the same interface. Public discovery also exposes request and response schemas without a key: engineers can inspect the publication contract before connecting the producer, rather than guessing its fields. Those are integration and contract-inspection advantages. They do not remove receiver deduplication or replace workflow orchestration.

## How should a message queue handle delayed reminders without duplicate effects?

Start with the delivery contract. For a support ticket reminder, the useful identity is the particular notification owed to a particular recipient, not the queue message's latest attempt. An illustrative identifier such as `ticket-482:followup-1:customer-73` should survive a retry, a worker restart, and a dead-letter redrive. These are application identifiers, not fields prescribed by a queue API. If a follow-up is deliberately rescheduled as a new notification, the application must decide whether that creates a new logical delivery; silently changing the identifier during error recovery defeats deduplication.

Identity survives retries.

There are two separate commits to consider: the receiver's business effect and the worker's acknowledgement of the queue message. A worker that records success before making the HTTP request risks dropping a notification; a worker that records it after the request can crash between the receiver's commit and its own record. Moving a local flag does not close that gap. The receiver needs to recognize the repeated identifier and return the result of the original logical operation, with its deduplication record committed atomically alongside the durable effect it controls.

Even that statement needs a boundary. If the receiver writes a database record and then calls a separate notification provider, the database transaction does not make the provider call atomic. The downstream provider must honor the same identity, or the design needs an explicit reconciliation step for uncertain outcomes. A queue's delivery guarantee does not extend automatically through every external side effect.

## Derive delay and acknowledgement policy from the commit boundary

Give support reminders their own queue so their lifecycle is explicit. At publication, calculate the delay from the desired reminder time and persist enough application state to reconstruct the intended delivery. Store the payload's identity independently of an individual consumption attempt. The worker consumes asynchronously, submits the outbound webhook with that identity, and acknowledges only after the receiver's completion contract has been satisfied. The Node.js producer and worker implement these responsibilities; changing runtime does not change the commit boundary.

An HTTP timeout is an unknown outcome. Treating it as proof that nothing happened is the failure mode that makes a perfectly ordinary retry send the same reminder twice. Retry with the original identifier, retain evidence of each attempt, and separate a retryable transport failure from a payload that requires correction. Once the retry policy is exhausted, retain the delivery in a dead-letter queue for investigation and controlled redrive. Redrive preserves identity too.

Limits belong in this design before product selection. For the unified API option described above, delayed messages have a 7-day ceiling, payloads have a 256 KB ceiling, and retention reaches at most 30 days; acknowledgement deletes the message. Standard queues provide at-least-once delivery, and the FIFO deduplication window is only 5 minutes. None of those limits establishes a durable record that a support customer received a reminder exactly once.

A finite delay horizon means a distant due date needs a durable application record and publication when it enters that horizon; that is an application scheduling policy, not permission to send an unsupported delay value. Keep support attachments outside the message and pass references instead. Retain an audit ledger separately when staff need delivery history after acknowledgement, and size receiver deduplication retention around the full retry and redrive policy rather than the interval between ordinary attempts.

Don't erase evidence.

For example, retaining a deduplication record for only 5 minutes cannot protect a logical delivery redriven the next day. This is a policy mismatch, even if both the queue and the receiver behave exactly as configured. Decide how long operators may redrive an old reminder, what happens after that period, and whether a corrected payload represents the original operation or a new one. Those choices determine which records can safely expire.

## Make the receiver's durable invariant executable

Check the publication schema before wiring the producer. This read-only Python example retrieves the queue publication contract through public discovery, which requires no key; the explicit Bearer header demonstrates the authentication convention used for authenticated operations. Set `INFRAI_ORIGIN` to the HTTPS API origin without a path and `INFRAI_API_KEY` to your credential. The example handles rate limits with bounded exponential backoff and honors Retry-After, surfaces other HTTP errors, and prints the contract rather than inventing publication fields. It does not publish a message.

```python
import email.utils
import json
import os
import time
import urllib.error
import urllib.request

origin = os.environ["INFRAI_ORIGIN"].rstrip("/")
if not origin.startswith("https://"):
    raise ValueError("Use an HTTPS API origin")
request = urllib.request.Request(
    origin + "/v1/discovery/queue.publish",
    method="GET",
    headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
)
for attempt in range(5):
    try:
        with urllib.request.urlopen(request, timeout=30) as response:
            print(json.dumps(json.load(response), indent=2))
        break
    except urllib.error.HTTPError as error:
        if error.code != 429 or attempt == 4:
            raise RuntimeError(
                f"HTTP {error.code}: {error.read().decode(errors='replace')}"
            ) from error
        delay = float(2 ** attempt)
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = email.utils.parsedate_to_datetime(retry_after)
                delay = max(delay, retry_at.timestamp() - time.time())
        error.close()
        time.sleep(max(0, delay))
```

The following Python program isolates the receiver's transaction boundary using the standard library. It is a runnable local demonstration, not a queue client or an HTTP server. The durable business effect here is inserting a support reminder into the receiver's database; it makes no claim about an external email or SMS being sent. Run it as a saved Python file to create a temporary database, apply the same illustrative delivery twice, and verify that only one reminder row exists. The same invariant belongs in the receiver used by the Node.js worker.

```python
import sqlite3
import tempfile
from pathlib import Path


def accept_reminder(db, delivery_id, ticket_id, recipient_id):
    with db:
        result = db.execute(
            "INSERT OR IGNORE INTO receipts (delivery_id) VALUES (?)",
            (delivery_id,),
        )
        if result.rowcount == 0:
            return False
        db.execute(
            "INSERT INTO reminders "
            "(delivery_id, ticket_id, recipient_id) VALUES (?, ?, ?)",
            (delivery_id, ticket_id, recipient_id),
        )
    return True


def main():
    with tempfile.TemporaryDirectory() as directory:
        db = sqlite3.connect(Path(directory) / "receiver.db")
        try:
            db.executescript(
                "CREATE TABLE receipts (delivery_id TEXT PRIMARY KEY);"
                "CREATE TABLE reminders ("
                "delivery_id TEXT PRIMARY KEY,"
                "ticket_id TEXT NOT NULL, recipient_id TEXT NOT NULL);"
            )
            delivery = ("ticket-482:followup-1:customer-73", "482", "73")
            assert accept_reminder(db, *delivery) is True
            assert accept_reminder(db, *delivery) is False
            count = db.execute(
                "SELECT COUNT(*) FROM reminders"
            ).fetchone()[0]
            assert count == 1
            print("One durable reminder after two delivery attempts.")
        finally:
            db.close()


if __name__ == "__main__":
    main()
```

Both inserts share a transaction. If insertion of the business record fails, the receipt must roll back too; otherwise the next attempt could be dismissed as a duplicate of work that never committed. In a real receiver, also bind identity to an authenticated sender and the original operation, so reuse of an identifier with different content becomes a conflict requiring investigation. The short example assumes an immutable payload and one local connection. Production concurrency, authentication, response handling, and retention need their own implementation.

The boolean result distinguishes a new insertion from a repeated operation. A repeated request should receive a response consistent with the original committed result, so the sender can finish its acknowledgement policy without creating another business effect. A malformed request or an identity conflict needs different handling; treating every refusal as a harmless duplicate would hide lost work.

## Compare systems at the boundary they actually own

The comparison is about responsibility, not a ranking of feature counts. RabbitMQ's acknowledgement documentation distinguishes publisher confirms from consumer acknowledgements; those mechanisms address broker handoffs, but they do not establish that a remote support system applied a business operation once. Apache Airflow and Temporal belong in the discussion when the requirement expands from a delayed reminder into orchestration. Neither label excuses an unspecified webhook receiver contract.

| Option | Relevant responsibility | Fit for this support workflow | Boundary to keep explicit |
| --- | --- | --- | --- |
| RabbitMQ | Messaging with publisher confirms and consumer acknowledgements | Evaluate when broker handoff and consumer acknowledgement control are central decisions | Remote webhook deduplication remains an application concern; validate delay configuration separately |
| Apache Airflow | DAG and workflow orchestration | Evaluate when reminders belong to a dependency-oriented workflow | A DAG alone does not specify how an external notification handles repeated requests |
| Temporal | Workflow orchestration | Evaluate when the support process needs orchestration beyond enqueueing a delayed message | Define external side-effect identity independently of workflow progress |
| BullMQ | Candidate for the Node.js implementation | Include in a runtime-specific evaluation when the scope is a reminder queue | Validate delay, retry, and idempotency requirements against its documentation before choosing |
| Unified REST queue option described above | Delayed publication and asynchronous consumption under a shared backend contract | Evaluate when several backend capabilities must share one integration surface | Respect the 7-day delay horizon and application deduplication boundary; no DAG orchestration or fan-out join primitive |

For the stated job, the queue is sufficient if the support application owns due dates, retry policy, and the receiver contract. The trade-off is that the application retains scheduling and deduplication responsibilities. The unified queue option is not suitable for DAG orchestration or fan-out joins; evaluate Apache Airflow or Temporal when those dependencies become the actual requirement. Another limitation is the absence of Kafka-style replay or multiple consumer groups, native debounce or throttle, and a topic broadcast primitive; separate queues are required to model multiple recipients of the same publication. A push subscription also requires a public HTTPS target, so a private receiver changes the consumption design. These are selection boundaries, not reasons to pretend a larger workflow system guarantees duplicate-free external notifications.

Cron does not change that conclusion. Its tasks target public HTTP URLs rather than hosted code execution, with a 900-second execution ceiling; longer work belongs behind a trigger that enqueues a message for workers. Triggers can jitter by seconds, paused schedules do not backfill missed triggers, nonstandard expressions such as `L` are unsupported, and recorded output is limited to its first 4 KB. A customer-facing delivery audit therefore belongs in the application ledger.

## Roll out the delivery contract before moving reminders

Start with one reminder type and a receiver that persists the delivery identity and business effect together. Before increasing traffic, exercise the ambiguous outcome deliberately: commit the receiver's record, lose its response, then retry the same identity. The acceptance criterion is one durable effect and a worker that can finish acknowledging the repeated delivery. Also exercise failure before commit and a controlled dead-letter redrive.

During migration, preserve existing reminder identities and give each pending reminder one authoritative publication owner. Keep the due-date ledger, attempt evidence, and deduplication records through the agreed redrive horizon. Only expand after those boundaries are observable; moving more messages cannot repair an undefined completion contract.

## Sources

References for broker handoffs, orchestration scope, and the Node.js queue evaluation:

- RabbitMQ, consumer acknowledgements and publisher confirms: https://www.rabbitmq.com/docs/confirms
- Apache Airflow documentation: https://airflow.apache.org/docs/
- Temporal documentation: https://docs.temporal.io/
- BullMQ documentation: https://docs.bullmq.io/
