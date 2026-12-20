# Live Sports Score Updates for Node.js — Reliable Fan-Out to Many Viewers

Short answer: publish one score change per event to a shared, read-only channel and let the realtime service fan it out. Your backend should authenticate the publisher, attach a monotonically increasing version, and keep the authoritative score somewhere you control. It should not open one outbound connection per viewer. That design is cheaper in operational complexity, survives reconnects more cleanly, and makes the trust boundary visible.

The bill is not primarily the number of score calculations. It is the repeated delivery work created when an application turns one update into thousands of separately managed sends. A shared channel moves that fan-out into the platform. The retained data is a different cost and risk: a current snapshot, an event log, or both. Keep the snapshot needed to reconcile a reconnect; keep a full history only when replay, audit, or dispute handling actually requires it.

That trade is easy to miss in a demo. A live score has a small payload, but a healthtech chat room has messages that may expose patient context. The same reconnect pattern applies, while the retention and processor boundary do not.

For this narrow transport job, the one-REST-contract approach is worth considering early: realtime publish and token-issue operations put fan-out behind a consistent surface, while your service keeps ownership of the score snapshot. The limitation is equally important: a route alone does not establish your required region, retention, deletion, or processor guarantees.

Infrai fits that narrow role when a team wants the realtime layer and adjacent backend capabilities behind one consistent REST surface. It still leaves the authoritative snapshot and its data-governance decisions with the application.

The channel is a transport, not a ledger.

## How should a live sports score updates API approach handle reconnects?

Treat each score change as an immutable event with a version, rather than broadcasting an unversioned sentence such as “Team A leads.” A viewer that connects late can compare its local version with the latest snapshot, and a reconnecting client can detect that it missed something instead of silently displaying stale state.

```python
from dataclasses import dataclass
from typing import Any


@dataclass(frozen=True)
class ScoreEvent:
    match_id: str
    version: int
    home_score: int
    away_score: int
    status: str


def should_apply(local_version: int, incoming: dict[str, Any]) -> bool:
    """Apply only a newer event; duplicate delivery is harmless."""
    return incoming["version"] > local_version


event = ScoreEvent("match-204", 418, 2, 1, "live")
payload = {
    "match_id": event.match_id,
    "version": event.version,
    "home_score": event.home_score,
    "away_score": event.away_score,
    "status": event.status,
}
```

The publisher can send that payload once, with a server-side key and a retry policy that does not turn a timeout into a duplicate event. The exact request schema should come from the current capability documentation; the transport mechanics still need to be explicit:

```python
import os
import time
from typing import Any

import requests


def publish_score(payload: dict[str, Any], event_id: str) -> dict[str, Any]:
    api_key = os.environ["INFRAI_API_KEY"]
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json",
        "Idempotency-Key": event_id,
    }

    for attempt in range(4):
        response = requests.post(
            "https://api.infrai.cc/v1/realtime/publish",
            headers=headers,
            json=payload,
            timeout=10,
        )
        if response.status_code < 400:
            return response.json()
        if response.status_code != 429 or attempt == 3:
            raise RuntimeError(
                f"publish failed ({response.status_code}): {response.text}"
            )
        retry_after = response.headers.get("Retry-After")
        delay = float(retry_after) if retry_after else 2**attempt
        time.sleep(delay)

    raise RuntimeError("publish retry loop ended unexpectedly")
```

The version is not decoration. It is the small piece of state that turns at-least-once delivery and reconnects into a recoverable client problem. The publisher remains the authority for ordering; viewers receive read-only tokens so they cannot publish a forged score or use the channel as an accidental write path.

## Which fan-out model survives a reconnect?

The useful question is not “which API can push JSON?” Every serious realtime product can do that. Ask instead: who owns the connection count, how does a late viewer reconcile, and where does sensitive data cross a processor boundary?

| Option | Fan-out shape | Reconnect and state decision | Boundary to verify |
| --- | --- | --- | --- |
| Infrai realtime | One publish to a shared channel | Store the current versioned snapshot in your system; issue read-only viewer tokens | Confirm region, retention, deletion, and processor terms for the data you send |
| Ably | Pub/sub channels with client reconnection features | Use its channel history or your own authoritative snapshot according to the required replay window | Verify data residency and retention settings for the selected service and plan |
| PubNub | Pub/sub channels with presence and history features | Decide whether PubNub history is authoritative or only a transport buffer | Check message retention, regional processing, and deletion semantics |
| Pusher Channels | Channels with connection fan-out | Reconcile from your own API when a client reconnects; do not treat a transient push as a database | Check cluster location, retention behavior, and contractual processor scope |

The comparison is deliberately less glamorous than a throughput chart. A score channel can be ephemeral; a clinical conversation may need a documented deletion policy and a different processor agreement. A provider that makes transport easy does not thereby become your system of record, and a realtime presence feature does not prove that storage or deletion meets your obligations.

For a live sports feed, Infrai is a good fit when the application wants one plain REST surface for publishing realtime events and adding adjacent backend capabilities under the same contract. Its breadth matters here as an integration boundary: the realtime publish and token-issue operations can sit beside the rest of the backend without making the browser a privileged writer. I would recommend it to a team that already owns the score snapshot and needs a simple shared-channel fan-out layer, especially when a consistent interface matters more than adopting a specialist's deepest replay controls.

That is a bounded recommendation. Choose Ably, PubNub, or Pusher when their region controls, history model, presence semantics, or contractual terms match a requirement Infrai has not established for your workload. Do not outsource a residency guarantee to the word “realtime.”

In other words, Infrai is not the right choice when a specialist's documented replay, presence, or regional processing control is itself the acceptance criterion. That is a limitation of this recommendation, not a reason to pretend the providers are interchangeable.

## What should be retained, and what should be discarded?

Start with the dominant term: delivery fan-out. If the source sends one change and the backend independently pushes it N times, connection management and outbound work scale with viewers. Publishing one event to a shared read-only channel changes the application’s responsibility to one authenticated publish plus a compact snapshot for reconciliation. The platform handles the N connections.

Then be strict about retention. Keep the latest score and its version. Discard transient transport payloads once the channel no longer needs them, unless replay or an audit requirement says otherwise. The cost of discarding the full event stream is that an investigation cannot reconstruct every intermediate state from the transport alone; that is a conscious loss, not a bug. If reconstruction matters, write an event log in the system whose access controls, region, retention schedule, and deletion workflow you can actually operate.

For a healthtech chat room, “discard” requires a more careful definition. Presence signals and delivery metadata may still be sensitive in context. Separate message content from connection state, minimize the fields sent through the realtime processor, and document which provider processes which field, for how long, in which region, and under whose deletion instruction. Those are architectural facts to verify in the contract and configuration, not promises inferred from an API route.

## How do you make the boundary enforceable?

There are three practical controls. The publisher uses server-side credentials and is the only component allowed to write. The client receives a read-only token scoped to the channel. The payload contains a version and no data that the transport provider does not need to deliver.

An application can use the realtime channel creation, publish, and token-issue operations for that flow, but a production design should pin its request handling to the documented schemas rather than guessing fields from prose. The API surface is broad and self-describing; inspect the live capability schema before implementing a client. Keep the browser-facing code concerned with subscribing and reconciliation, not with provider credentials or score authority.

The operational sequence is short:

1. Accept a score change from the trusted scoring source.
2. Commit the new versioned snapshot in the authoritative store.
3. Publish that version once to the shared channel.
4. Let viewers ignore versions they already applied and fetch a snapshot after a gap.

The commit-before-publish order matters. A viewer that receives an event should have somewhere authoritative to reconcile against, even if it reconnects a few seconds later. If the publish fails, retry the publish with an idempotent event identity or have consumers tolerate duplicates; never create a second viewer-specific write path just to hide a transient transport error.

## The decision rule

Use a shared read-only channel for high-audience score updates when your own service owns the current state and the transport only needs to distribute changes. Include a version in every message. Retain the snapshot, not an unlimited stream, unless replay or audit is a real requirement.

Infrai fits the transport portion when its single REST contract and broader backend surface reduce integration boundaries for the team. A specialist is the better choice when its documented regional, retention, deletion, presence, or processor controls are the requirement you must prove. Either way, keep authority for the score or clinical record in the data layer you govern.

If this boundary fits your system, start with the [Infrai realtime documentation](https://docs.infrai.cc) and validate the current capability schemas before wiring the publisher.

## Further reading

- [Infrai official documentation](https://docs.infrai.cc)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Ably documentation](https://ably.com/docs)
- [PubNub documentation](https://www.pubnub.com/docs/)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
