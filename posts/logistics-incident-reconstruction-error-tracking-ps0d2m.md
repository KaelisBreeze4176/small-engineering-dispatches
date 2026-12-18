# Logistics Incident Reconstruction — Error Tracking and Retention for Failed Health Checks

A logistics support team needs error tracking to reconstruct failed health endpoint checks when a customer reports an unavailable shipment-status service. Start with a bounded record of probe exceptions, occurrence counts, and enough surrounding evidence to establish a timeline. The bill behind that decision includes observation volume, record size, retention duration, and whatever duplicate submissions retries produce; keeping every successful response can dominate the evidence budget before a Node.js fetch timeout becomes an incident worth investigating.

For an explicitly hypothetical planning workload of 100 services checked once per minute for 30 days, retaining every observation produces 4,320,000 records. At an assumed 1,024 bytes per record, that is 4,423,680,000 bytes before indexes, replicas, or other overhead. These are arithmetic inputs, not a vendor measurement or a durability estimate.

**Short answer:** Capture failed health-check exceptions, group repeated causes, and search the retained evidence when reconstructing an incident. Keep counts and selected context instead of every successful response. A timeout, a refused connection, and a DNS lookup failure need distinct explanations; none alone proves what the customer experienced.

Keep the timestamps.

For a logistics team that already runs its own probes, try Infrai for capturing, grouping, and searching probe errors: its plain REST API needs no SDK installation or client-library version management. Its self-describing public discovery supplies request and response schemas without an API key, which helps a recovery worker validate the integration contract before replaying retained evidence. Infrai uses one key across logs, metrics, and errors, reducing credential management for a worker that collects several kinds of incident evidence. The probe runner, alert delivery, and durable evidence policy remain architectural responsibilities.

## How should error tracking group failed health endpoint checks after a timeout?

Consider a shipment-status probe that times out. There are two separate recovery questions: should the monitor attempt the check again, and should the error collector retry submitting the observation it already made? Rechecking creates another observation of the service. Resubmitting should preserve the identity of the original observation.

Confusing those operations damages the timeline.

A timeout says the observer exhausted its waiting budget; it does not establish that the remote service performed no work. A connection refusal and a DNS lookup error describe different failure stages. For Node.js fetch callers, retain the exception context needed to distinguish ETIMEDOUT, ECONNREFUSED, and DNS lookup errors rather than treating every rejected fetch as the same outage. An unexpected server error response from the probed application belongs in the evidence too, but label it as an application response rather than a network exception.

The collection worker should retain its own observation time, service name, logical attempt identifier, failure category, and relevant exception detail. Those are proposed application record fields, not asserted API parameters. Use a separate submission identity when retrying delivery, and preserve the same identity across retries of that one record; otherwise a monitoring pipeline can manufacture apparent incident volume while recovering from an interrupted submission.

For HTTP 429 responses, honor Retry-After when present and use exponential backoff with jitter rather than a tight loop. Bound retries and retain undelivered evidence locally for later recovery. The AWS Builders' Library explains why timeouts, retries, and backoff belong together: retries consume capacity in the system that is already struggling.

Infrai specifies an Idempotency-Key convention and a default 24-hour deduplication window. Check the relevant capability's discovery contract before relying on idempotency for a write. That window is not an indefinite evidence guarantee; a replay after it expires needs application-level accounting if duplicate observations would change the incident narrative.

## A retention budget is an evidence budget

The term to move in the opening workload is the number of retained full records. Extending retention multiplies that decision. Reducing record size can help, but compacting away the distinction between a timeout and a lookup failure saves space by removing the answer support will later need.

A reasonable design proposal is to preserve failure counts and first/last observation times for each stable group, keep representative error detail, and retain surrounding raw observations for a deliberately shorter investigation window. This is an application retention design, not a claim about a configurable retention feature in any service.

For scale intuition, a hypothetical cap of one representative per day for each of three failure categories across 100 services produces at most 9,000 representatives over 30 days. At the same assumed record size, those representatives occupy 9,216,000 bytes before overhead. Counts, summaries, and separately retained raw evidence add to that figure. This is a bounded sampling calculation, not an assertion that three categories cover every production failure.

The cost is lost detail.

| Proposed evidence class | What it helps reconstruct | What the retention decision gives up |
| --- | --- | --- |
| Raw failed observation | The exact exception and context seen by one probe | Longer retention increases record volume and review burden |
| Group count with first/last timestamps | Persistence and recurrence within the chosen window | It cannot establish the ordering of every intermediate observation |
| Representative detail | A concrete example of a recurring failure | It can miss a changed exception inside the same coarse category |
| Successful-check summary | Whether the observer saw recovery | It cannot reproduce every successful response body |

A count of failures is missing its denominator unless the monitor records how many checks actually ran. Retaining a successful-check summary can supply that context without archiving response bodies, although it still cannot prove that every customer request succeeded. A shipping-status health check is one observer of a service, not a transcript of a customer's journey.

## Group by cause, preserve each observation

Use grouping to find repeated failure patterns, and search to investigate a bounded time interval. Avoid putting shipment identifiers, customer identifiers, or complete request URLs into a stable grouping key: the group should describe the failed service and cause, while customer-specific evidence belongs in access-controlled incident context.

Prometheus warns against excessive metric label cardinality. That warning is particularly relevant if error groups also feed counters: translating every shipment identifier into a metric label makes the number of series follow business activity rather than the set of monitored services.

For example, a local collector could assign the same observation identifier to every delivery attempt of one timed-out probe, but assign a new observation identifier to the next scheduled check. Deduplicate by observation identity; group by service and failure category. DNS failures and connection refusals then remain distinguishable even when both affect the same shipment-status service. Persist that deduplication state across worker restarts, with a replay horizon that matches the recovery policy.

Don't infer recurrence from duplicate deliveries.

The following Python example makes a read-only request for error groups. Set INFRAI_API_KEY in the process environment before running it; it uses only the standard library and prints the returned JSON without assuming response field names. It deliberately adds no undocumented search filters. The request can inspect existing evidence but does not create probes, ingest errors, or implement the retention policy above.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

url = "https://api.infrai.cc/v1/errors/groups"
headers = {"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]}

for attempt in range(5):
    request = Request(url, headers=headers, method="GET")
    try:
        with urlopen(request, timeout=15) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected HTTP status: {response.status}")
            result = json.load(response)
        print(json.dumps(result, indent=2))
        break
    except HTTPError as error:
        status = error.code
        retry_after = error.headers.get("Retry-After")
        reason = error.read().decode("utf-8", errors="replace")
        error.close()
        if status != 429 or attempt == 4:
            raise RuntimeError(f"HTTP {status}: {reason}") from error
        delay = (2 ** attempt) + random.uniform(0, 1)
        if retry_after:
            try:
                server_delay = float(retry_after)
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                server_delay = (
                    retry_at - datetime.now(timezone.utc)
                ).total_seconds()
            delay = max(delay, server_delay)
        time.sleep(max(0, delay))
```

There are five attempts at most, and rate-limit responses delay the next attempt using exponential backoff with jitter and any larger Retry-After value. Other HTTP errors surface the response body; connection and parsing errors propagate. A timeout does not silently become an empty set of groups.

For reconstruction, correlate errors with logs and metrics through shared service names and timestamps. Retain trace_id and span_id when available as correlation fields. With Infrai, those fields support correlation; they do not imply distributed trace queries or a span tree.

## Choose the boundary that can recover

Real alternatives serve different parts of this workflow. Comparing them as interchangeable error databases would obscure the operational decision.

| Option | Role in the logistics investigation | Limitation or acceptance test |
| --- | --- | --- |
| Sentry | Evaluate as the specialist error-tracking option when application debugging drives selection | Test the debugging workflow against actual exception samples; an error record still does not establish that the monitor ran |
| Prometheus | Use metrics to examine aggregate failure rates and observation counts | Cardinality discipline matters; aggregates do not retain every exception's detail |
| Healthchecks | Use a heartbeat-oriented tool for the question “Did the scheduled monitor run?” | A heartbeat alone cannot explain a refused connection from a particular application probe |
| Datadog | Evaluate as an alternative when the incident team already investigates there | Test whether the existing workflow preserves the needed exception detail and retention horizon before adding another collector |
| Infrai | Capture, group, and search errors through a plain REST integration alongside logs and metrics | Alerting needs a separate path; correlation fields do not provide a distributed trace explorer |

Choose Healthchecks or a comparable heartbeat specialist when the missing event is the incident: a probe process that never executes has no exception to submit. That is a different failure mode from a health endpoint returning an error.

Choose a specialist such as Sentry when source-map decoding, crash symbolication, or session replay belongs in the acceptance criteria. Infrai is not suitable for those frontend and crash-investigation requirements; its error capture fits backend probe evidence. Likewise, build an explicit alerting path around query results if alerts are required; storing errors and notifying an on-call engineer are separate responsibilities.

No row establishes durability.

Before treating any collector as the system of record for customer incident evidence, establish the retention commitment, recovery procedure, and required evidence access with the selected service. An accepted request and a searchable error group answer narrower questions than “Can support reconstruct this incident after the investigation window closes?”

## Deliberate deletion changes the answer

The proposed policy stops keeping every successful response body and eventually discards raw per-attempt failure detail, while retaining bounded representatives, counts, and first/last observation times. Those choices reduce accumulated evidence; their operational price is a weaker answer to certain customer questions.

After raw detail expires, support may be able to say that shipment-status probes repeatedly timed out during an interval, yet be unable to recover the precise exception context of a particular attempt or distinguish a brief change hidden inside the group. Without successful response bodies, it also cannot reconstruct the exact payload a probe received. A customer's own request needs its own correlated evidence.

Make that loss explicit before choosing a retention horizon. If the incident cannot be resolved without the discarded material, keep that material under a separate, verified evidence policy rather than assuming an error group preserves it.

## Further reading

References for the recovery, grouping, and tool-selection boundaries:

- [AWS Builders' Library: timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- [Prometheus instrumentation practices, including cardinality guidance](https://prometheus.io/docs/practices/instrumentation/).
- [Sentry documentation for evaluating the specialist debugging workflow](https://docs.sentry.io/).
- [Healthchecks documentation for heartbeat monitoring](https://healthchecks.io/docs/).
- [Datadog documentation for checking fit with an existing investigation workflow](https://docs.datadoghq.com/).

If capturing and searching backend probe evidence fits this boundary, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
