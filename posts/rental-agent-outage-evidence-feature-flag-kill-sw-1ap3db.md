# Rental Agent Outage Evidence — Feature Flag Kill Switch, Health Monitoring, and Retention

A property-management team needs to explain which maintenance requests entered an AI agent loop before an outage kill switch took effect. The least complex useful starting point is a versioned feature decision recorded beside each loop outcome, with a separate health check for the fallback path. The bill includes agent execution, telemetry ingestion, retained evidence, and retrieval; for the telemetry portion, volume can dominate before retention becomes the interesting question.

TL;DR: Keep compact decision and outcome events for every affected loop, including the flag version actually evaluated, elapsed time, and cost-accounting inputs. Disable new admissions through a feature flag kill switch, observe adoption across workers, and use health monitoring to verify that the ordinary maintenance-request path still works. Retain verbose loop details for a shorter, explicitly chosen window. This makes incident reconstruction the selection criterion for a small SaaS, rather than the number of dashboard features.

## Count the evidence before choosing its retention

Consider a sizing exercise, not a production measurement: assume 10,000 maintenance-agent loops per day, 20 verbose events per loop, and 2,000 bytes per event. That produces 400,000,000 bytes per day before transport overhead or compression. Two compact boundary events of 500 bytes each would instead produce 10,000,000 bytes per day. Under these assumptions, verbose events account for forty times the ingestion volume of the compact pair. These are payload sizes, not an invoice estimate.

The public pricing reference identifies log ingestion as a separately metered activity, which is enough to justify measuring bytes before treating stored gigabytes as the whole bill. It doesn't establish that ingestion dominates this particular application's total spend: model execution, storage, queries, and other charges need their own measurements. No current unit price is necessary for this decision.

The change that moves the modeled term is to emit less verbose material at the source, while keeping the compact pair complete; merely shortening retention leaves those already-ingested bytes unchanged. The Twelve-Factor logging guidance treats logs as event streams and places routing and storage outside the application. That separation is useful here: application code emits evidence, while the collection pipeline applies the retention policy. It doesn't promise durable delivery.

Count missing events.

For this design, preserve the compact record longer than verbose steps, and make both windows explicit deployment settings. A proposed starting policy might retain compact evidence for 30 days and verbose details for 24 hours; those numbers are review inputs, not a compliance rule or an assertion about typical incidents. Select the windows against the team's actual investigation delay. A maintenance complaint discovered after a weekend is a different requirement from an alert investigated within minutes.

## What must survive a feature flag kill switch during an outage?

The reconstruction question is precise: which maintenance requests were admitted to the new agent behavior, under which decision version, and what happened afterward?

A control-plane timestamp saying “disabled” cannot answer that by itself. Require each worker to record the version it actually evaluated at admission, then compare those observations with the intended disabled version. A worker that hasn't reported adoption remains an unresolved exposure, even if the administration screen looks settled.

Use opaque request and loop identifiers, the feature key, evaluated version, admission decision, worker identity, event identifier, and outcome as the proposed compact schema. Include a wall-clock event timestamp for correlation and measure elapsed durations locally with a monotonic clock. Store an explicit missing or incomplete outcome when reconciliation cannot find a matching terminal event. Don't interpret absence as success.

| Evidence policy | Reconstruction it supports | Deliberate boundary |
| --- | --- | --- |
| Compact admission and outcome events for every loop | Relate exposure, evaluated flag version, duration, and terminal state | Cannot explain every internal reasoning step |
| Short-lived verbose step events | Inspect an individual tool sequence while details remain available | Later investigations lose intermediate content |
| Worker adoption observations | Identify workers still evaluating an older decision | Silence requires investigation; it isn't an acknowledgment |
| Fallback-path health results | Check that disabling agent work preserves maintenance intake | A passing probe doesn't prove every tenant workflow works |

A kill switch needs a defined admission boundary. In the proposed policy, a disabled decision sends new requests to ordinary maintenance intake; it doesn't imply that an already-running loop has been canceled. If an agent can send a message or create a work order, add a separate authorization check immediately before that side effect, and define what happens to work already submitted. Otherwise, “off” describes only the front door while the incident continues inside. Choose failure behavior per operation. For the experimental agent branch, defaulting to disabled when a fresh decision cannot be obtained is a defensible containment policy, provided the fallback remains usable. That same default shouldn't silently discard a tenant's maintenance request. Record the fallback outcome, too. For an acceptance test, pause a loop just before work-order submission, disable the branch, then resume it: the expected result must be specified before the test runs, including whether the request enters ordinary intake or awaits review. Preserve that outcome under the same request identifier so containment doesn't erase the tenant's work.

## Record latency and cost without retaining every payload

The following Python example models the compact boundary events around one admitted loop. The versioned decision is an input from the application's flag adapter; the example implements neither a distributed flag service nor cancellation. Its event sink and agent callback are injected so the evidence contract can be tested independently of a monitoring product.

```python
from time import monotonic_ns, time_ns
from uuid import uuid4


def observe_loop(request_id, decision, run_agent, emit):
    loop_id = uuid4().hex
    common = {
        'request_id': request_id,
        'loop_id': loop_id,
        'feature': 'maintenance_agent',
        'flag_version': decision['version'],
        'admitted': decision['enabled'],
    }

    def record(kind, **fields):
        emit({
            **common,
            'event_id': uuid4().hex,
            'event': kind,
            'timestamp_ns': time_ns(),
            **fields,
        })

    record('admission')
    if not decision['enabled']:
        record('outcome', outcome='fallback_required')
        return None

    started = monotonic_ns()
    outcome = 'error'
    usage = None
    try:
        result, usage = run_agent()
        outcome = 'completed'
        return result
    finally:
        record(
            'outcome',
            outcome=outcome,
            elapsed_ms=(monotonic_ns() - started) / 1_000_000,
            usage=usage,
        )
```

Here, `usage` is an application-defined accounting record, not a monetary amount. Its contract should identify each billable attempt, the execution configuration, and the units reported by that attempt. Attach a versioned rate schedule during reconciliation if a monetary estimate is needed. An unknown usage record stays unknown; converting it to zero would make a failed loop look free precisely when the accounting evidence is weakest. For retries, aggregate all attempts rather than just the final successful response.

This example has a deliberate delivery boundary: an `emit` failure propagates, and process termination can prevent the terminal event from being written. In deployment, specify whether the compact sink acknowledgment means accepted into memory or durably committed, how duplicate delivery is deduplicated, and how a stalled sink affects admission. If admission must be reconstructable after a crash, require a durable admission acknowledgment before launching the agent. That requirement adds latency and couples availability to the evidence path. It belongs in the decision table for the system.

Latency also needs a boundary.

The duration above covers the admitted callback and excludes the initial evidence write; it therefore cannot represent the tenant's full request latency. Measure that separately at the request boundary, including fallback execution and evidence overhead. Keep both definitions visible in charts so a faster agent callback cannot conceal slower maintenance intake.

## Verify containment, then accept the evidence you will lose

Before a rollout, exercise a stale worker, an unavailable decision source, a duplicate event, and termination between admission and outcome. These are proposed failure tests, not reported incidents. Verify that the intended disabled version reaches every serving worker, that older versions remain visible until resolved, and that a synthetic maintenance request completes through the fallback. A process-alive check alone is insufficient evidence for that acceptance rule.

During an outage, record the disable decision, watch the last observed enabled admission, and investigate admissions carrying older versions. Keep agent work and ordinary intake as separate health signals. Re-enable only after the broken behavior has a bounded test and the fallback has remained usable; don't make a quiet dashboard the recovery condition when the evidence pipeline itself may be delayed.

The operational trade-off is ownership: someone must maintain the event schema, reconcile unfinished loops, and review retention after investigations. A smaller event stream is useful only if it still answers who was exposed and whether containment worked.

Deliberately stop keeping verbose prompts, tool payloads, and intermediate outputs after the short window. Keep the compact admission, version, outcome, latency, and accounting evidence for the longer one. Once verbose detail expires, a later investigation may establish that a maintenance request entered the enabled branch and failed after a particular duration, yet be unable to reconstruct the exact internal sequence.

Accept that loss explicitly.

If the team needs that sequence after its normal investigation delay, extend the relevant retention window and measure the resulting volume.

## References

The logging reference supports the event-stream separation used here. The pricing reference supports including ingestion in the telemetry bill. The schema, sizing assumptions, retention windows, and containment rules above are proposed engineering choices; neither reference guarantees their completeness or durability.

## Further reading

- The Twelve-Factor App, Logs: https://12factor.net/logs
- Log ingestion and retention billing reference: https://aws.amazon.com/cloudwatch/pricing/
