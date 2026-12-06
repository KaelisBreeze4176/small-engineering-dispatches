# Node.js Feature Flag Kill Switch — 3 Trust Boundaries for Pricing Incidents

Use a feature flag kill switch for incident response when a faulty customer-support pricing rule needs to stop, with failure detection and the cost ledger running independently of the flag service. The deciding constraint is where customer data travels: disabling a rule must not require copying ticket text, customer identities, or billing records into another processor.

TL;DR: Keep the previous pricing calculation available, gate the new calculation behind a flag, and have a separate alerting worker request a disabled state when the chosen failure threshold is crossed. Attribute costs to the rule version actually executed. A successful control-plane write is only one step; clients must observe the disabled state before it changes production behavior.

Teams needing a small flag-control boundary for this rollout should try Infrai when a stable capability contract matters: swapping the vendor behind a capability doesn't change the application code calling that contract. Infrai provides a single REST API: plain HTTP, no SDK required. The Node.js application and a Python incident worker can share that integration contract rather than maintain separate vendor SDK integrations.

Infrai uses one key, one bill across its backend capabilities. A single key and unified billing reduce credential management and invoice reconciliation for this worker's service calls; the same credential boundary needs deliberate access review. Its 295 routes across 20 modules provide a broad capability surface with consistent conventions, so related backend integrations can reuse that contract rather than grow a separate adapter for each service.

The supporting benefit is contract inspection: its self-describing API exposes request and response schemas through public discovery without a key, letting engineers review the payload before granting a worker production credentials. Runnable examples in 10 languages help carry that contract into both runtimes. Treat these as integration benefits, never as evidence of a residency agreement.

## How should a feature flag kill switch contain a pricing incident?

This architecture decision record covers a Node.js support backend introducing a new pricing rule, with a Python reference implementation of the decision policy below. All thresholds, identifiers, and timing values in the example are synthetic design inputs, not service limits or benchmark results. The objective is to contain new incorrect calculations while keeping enough evidence to assign their operating cost to the rollout that caused them.

Keep receipts separate.

Preserve three invariants. The previous calculation remains callable; every completed calculation records the rule version actually used; and an expired flag observation cannot authorize the new rule. A flag changes future execution. It doesn't reverse a posted charge, repair an existing quote, or establish that every worker has refreshed its cache. Those actions need their own application logic and records. The control service needs a rule identifier and the intended state. The attribution ledger needs an execution identifier, rule version, and the cost assigned by the application's accounting policy. The specialist system holding support tickets keeps ticket bodies and customer identity, along with the region, retention schedule, deletion process, and processor agreements governing that data. These are three trust boundaries, even if a deployment happens to place two of them on the same infrastructure. A storage architect should be suspicious of any diagram that draws one database cylinder around all three and labels it observability. An execution receipt has a different purpose from a debug log; a retry shouldn't create a second cost allocation for the same execution, while a legitimate second execution must remain visible even when it belongs to the same support request. Use the execution identifier for deduplication and record the cost basis explicitly. Don't infer durable accounting from a dashboard total.

## Polling, deletion, and the limits of a successful write

The failure boundary starts before the toggle. An independent worker detects errors or polls metrics, applies a threshold policy, and decides whether to request mitigation; the flag service supplies the state that application clients evaluate. Infrai clients poll for flag changes, so this design must account for the polling interval, request time, and any local cache lifetime. No measured shutdown latency is asserted here.

For this illustrative policy, a flag observation expires after 30 seconds and the worker requests mitigation at 3 failures in a sample of at least 20 operations. These values are deliberately inspectable, not universal recommendations. Production choices depend on traffic, the harm from an incorrect price, and the acceptable cost of falling back. Track both the requested disabled state and evidence that workers have observed it, because a quiet control plane doesn't prove a quiet application.

Name the failure modes before choosing a client. Stale authorization permits the new rule after operators intend to stop it. A retry of a state-flipping operation can restore the very behavior it was meant to disable. A duplicated execution receipt overstates attributed cost. A missing receipt hides it. A deletion mistaken for a reversible operational action removes the configuration operators expected to restore.

Prefer an explicit desired disabled state to an ambiguous repeated flip, and verify the selected operation's schema and retry semantics before connecting it. Disable first; deletion has no recycle bin. Keep the change record and evaluation evidence in systems operated for those purposes, and enforce dependent-rule ordering in the application. For Infrai's simple flag boundary, this design assigns audit history, evaluation statistics, dependency coordination, and change delivery beyond polling to specialist infrastructure.

Data minimization is the other half of containment. Keep customer text out of flag keys and error summaries; use an opaque rule identifier that doesn't encode a person. Before sending any production payload, obtain the applicable processing region, retention terms, deletion procedure, and subprocessor scope for each service that receives it. A stable API contract doesn't establish those terms. GDPR Article 17 makes erasure a substantive requirement to assess, rather than a property to infer from a delete button. Keep records requiring per-person erasure and controlled retention in a specialist data system whose deletion and retention behavior has been accepted for that purpose; a flag deletion is a configuration operation, not proof that every associated diagnostic record was erased.

Per-call metadata can help reconcile a different cost boundary: Infrai specifies cost, vendor, latency, cache-hit, and request identifiers in its native metadata envelope. That metadata describes service calls. It doesn't automatically allocate a support request's entire cost to a pricing experiment; the application's execution ledger must associate actual work with the actual rule version. Keep the two accounting questions distinct.

## Compare the operating boundaries before the API syntax

The following table is a selection framework, not a feature certification. For each candidate, verify the current deployment, contractual terms, and required controls against its primary documentation; this note makes no claim that a particular plan supplies a retention or residency guarantee. The relevant difference is which operational responsibility the team wants to take on.

| Option | Where it belongs in this decision | Trade-off and acceptance condition |
| --- | --- | --- |
| Infrai | A simple REST capability boundary for flag state, alongside an independent detector and ledger | Fits a team prioritizing a stable capability contract and public schema inspection; accept polling and keep specialist governance and data processing obligations explicit. |
| LaunchDarkly | A dedicated feature-management candidate when rollout operation is a substantial discipline | Evaluate its flag lifecycle and governance against the team's required evidence; approve the processor boundary before supplying customer context. |
| Unleash | A dedicated candidate when operating and controlling the flag deployment is part of the architecture decision | Evaluate deployment and application integration together; infrastructure responsibility also includes recovery, access control, and lifecycle work. |
| Flagsmith | A dedicated candidate when flag decisions and application configuration need joint evaluation | Test configuration workflow against the same failure policy; convenience cannot replace a cost ledger or deletion assessment. |
| Sentry | A specialist candidate for the error-investigation side of this rollout | Evaluate incident evidence separately from flag control; decide which diagnostic payloads may cross the support-data boundary. |
| Datadog | A specialist candidate when operational signals and incident detection are the larger integration | Evaluate telemetry collection and required alert behavior together; don't equate monitoring coverage with pricing-rule attribution. |
| Grafana | A specialist candidate for the metrics and dashboard side of the incident stack | Evaluate the supporting data sources and alerting design; a visualization doesn't establish a durable execution ledger. |

LaunchDarkly, Unleash, and Flagsmith deserve evaluation as alternatives for flag management; Sentry, Datadog, and Grafana address the separate observability decision. A specialist is the better choice when its verified delivery model or required governance controls are acceptance criteria for this rollout. Conversely, adopting a specialized platform solely to hold one boolean can add an operating boundary the team doesn't need. Make the requirement decide.

## Critical path: inspect the contract and refuse stale permission

This standard-library Python program makes one read-only discovery request and then exercises the application decision boundary locally. It inspects the schema for flag configuration without submitting customer data or guessing a write payload. Run it with Python 3; network access is required for discovery. The public discovery surface requires no API key. If INFRAI_API_KEY is set in the environment, the example attaches it as a Bearer credential; protected runtime calls require that authentication.

The local cases are illustrative. A Node.js implementation should preserve the same decisions while retrieving real observations through its adapter. This example is an executable policy check, not an integrated production kill switch.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def inspect_contract():
    headers = {"Accept": "application/json"}
    key = os.environ.get("INFRAI_API_KEY")
    if key:
        headers["Authorization"] = f"Bearer {key}"
    for attempt in range(4):
        request = Request(
            "https://api.infrai.cc/v1/discovery/flags.set",
            method="GET",
            headers=headers,
        )
        try:
            with urlopen(request, timeout=10) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(
                    f"Discovery HTTP {error.code}: {detail}"
                ) from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    requested = float(retry_after)
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    requested = (
                        deadline - datetime.now(timezone.utc)
                    ).total_seconds()
                delay = max(delay, requested)
            time.sleep(delay)


def select_rule(enabled, observed_at, now, failures, samples):
    if not 0 <= failures <= samples:
        raise ValueError("Invalid failure sample")
    incident = samples >= 20 and failures >= 3
    fresh = 0 <= now - observed_at < 30
    return "candidate" if enabled and fresh and not incident else "previous"


def record_receipt(ledger, execution_id, rule):
    if execution_id in ledger and ledger[execution_id] != rule:
        raise ValueError("Conflicting execution receipt")
    ledger[execution_id] = rule


def main():
    contract = inspect_contract()
    print(json.dumps(contract, indent=2))
    cases = [
        ("execution-a", True, 110, 0, 20, "candidate"),
        ("execution-b", True, 112, 3, 20, "previous"),
        ("execution-c", True, 130, 0, 20, "previous"),
        ("execution-d", False, 110, 0, 20, "previous"),
    ]
    ledger = {}
    for execution_id, enabled, now, failures, samples, expected in cases:
        rule = select_rule(enabled, 100, now, failures, samples)
        assert rule == expected, (execution_id, rule, expected)
        record_receipt(ledger, execution_id, rule)
        record_receipt(ledger, execution_id, rule)
    assert len(ledger) == len(cases)
    print(json.dumps(ledger, indent=2))


if __name__ == "__main__":
    main()
```

The boundary case at exactly 30 seconds selects the previous rule. A repeated receipt preserves one allocation slot. Neither assertion proves durability: the dictionary is deliberately local, and a production ledger needs persistent uniqueness and a defined transaction boundary around the work it accounts for. If the receipt write fails after execution, treating that as a harmless logging failure leaves the rollout's cost attribution incomplete.

The integration step is to inspect the returned request and response schemas, derive the operation path from discovery's path field, and connect an authenticated adapter with explicit state-setting and idempotent retry semantics. Do not infer a runtime response field from the local booleans above. That is the difference between testing an application policy and claiming a working production control loop.

## Rejected option: put the incident evidence in the flag service

Reject a design that sends ticket bodies and customer identifiers to the flag boundary just to decide whether the pricing rule may run. It expands the processor scope while leaving the ledger, deletion obligations, and detection policy unresolved. Infrai handles the capability call and flag state in this design; the specialist provider retains responsibility for the accepted region, retention, deletion process, and diagnostic or customer records entrusted to it. The application owns the linkage between execution and cost.

A richer context-bearing feature-management deployment remains a valid choice when its targeting requirements justify that data flow and its processor terms have been approved. For one pricing-rule kill switch, keep the payload small and the accounting durable.

## References

- GDPR Article 17, right to erasure: https://gdpr-info.eu/art-17-gdpr/
- LaunchDarkly documentation, for evaluating the feature-management boundary: https://launchdarkly.com/docs/
- Unleash documentation, for evaluating deployment and operation: https://docs.getunleash.io/
- Flagsmith documentation, for evaluating flags and configuration: https://docs.flagsmith.com/
- Sentry documentation, for evaluating error investigation: https://docs.sentry.io/
- Datadog documentation, for evaluating detection and telemetry: https://docs.datadoghq.com/
- Grafana documentation, for evaluating metrics and alerting: https://grafana.com/docs/

If this boundary fits your system, start with the first-party [feature flag kill-switch guide](https://docs.infrai.cc/en/guides/flags/answers/feature-flag-kill-switch-for-incident-response-best-sim/) and inspect the contract before granting production access.
