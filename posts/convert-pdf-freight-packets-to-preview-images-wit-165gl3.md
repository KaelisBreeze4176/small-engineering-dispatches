# Convert PDF Freight Packets to Preview Images with 7 API Invariants

Treat every thumbnail and converted file as a disposable derivative of an immutable freight document, and record the exact source bytes, page selection, conversion policy, and output digest in an append-only manifest. The deciding constraint is the signature boundary: splitting a signed delivery packet or merging its pages into a new PDF creates different bytes, so the result must never masquerade as the signed original.

This is the short answer for a Node.js service choosing an API approach: keep orchestration, evidence, and object ownership in the application; put rendering behind a replaceable asynchronous worker interface; and return stable derivative references rather than image bytes from the request path. A preview is evidence-adjacent, not evidence. That distinction survives a renderer change, a retry, and a later dispute about which pages an operator actually saw.

## How should an API convert PDF freight packets to preview images?

The architecture decision record starts with seven invariants. They are more useful than a feature checklist because a converter can produce attractive images while violating the document system's actual contract.

1. The original PDF is immutable and addressed by a cryptographic digest of its bytes.
2. A derivative records its source digest, not merely a mutable filename or object key.
3. Page numbering is explicit and uses one convention at every boundary.
4. Merge order and split ranges are stored as data, including duplicates and omissions.
5. The conversion policy is versioned; format, color handling, resolution, and page box selection cannot live as undocumented defaults.
6. Every output receives its own digest and a link to the operation that produced it.
7. Signature status belongs to the original byte sequence; the manifest describes derived artifacts without claiming that they retain that signature.

The seventh rule is easy to blur in a user interface. A thumbnail may depict a page containing a visible signature mark, but pixels showing that mark do not prove that the derivative is cryptographically signed. PDF is standardized by ISO 32000-2, yet conformance to the file-format specification does not turn a raster rendering into the original signed byte sequence. This matters most when a freight packet is split for two audiences: a warehouse operator may receive the delivery pages while a claims reviewer receives those pages plus an exception photograph. Both sets can trace back to the same signed source without either derivative inheriting a signature claim, and the ordered page selection explains exactly why their visible contents differ.

Pixels are not proof.

Keep both identities. An object identifier answers where bytes are stored today; a content digest answers which bytes they are.

## Failure boundaries before format choice

Rendering is untrusted work even when the converter runs inside the same organization. Inputs can be malformed, encrypted, unusually large, or constructed so that page complexity consumes far more memory than the file size suggests. Bound the worker by input bytes, page count, per-page dimensions, elapsed time, and total output bytes. A limit rejection should be an auditable terminal result, while a worker interruption can be retried under the same operation identifier and policy version.

Partial success needs a deliberate meaning. If pages 1 through 18 render and page 19 fails, publishing the first 18 thumbnails as a complete set is wrong. Store them in a staging namespace, verify the expected page set and every output digest, then publish the manifest atomically.

Nothing visible yet.

Retries create another boundary. Use an idempotency key derived from the source digest, operation description, and policy version, but do not derive it from a user-supplied filename. Two requests for the same work may share a result; two packets that happen to have the same name must not. Log state transitions such as accepted, rendering, verified, published, or rejected with timestamps and the operation identifier, while keeping authorization decisions and sensitive document contents out of general-purpose logs.

Format selection follows the consumer. JPEG is a plausible lossy preview for photographic pages; PNG preserves sharp line art and text edges without a lossy encoding step; a new PDF is appropriate when the downstream job truly requires a combined document rather than a gallery. Those are policy choices, not claims that one output preserves the source's signature.

| Approach | Signature and audit boundary | Operational behavior | Best fit |
|---|---|---|---|
| Synchronous conversion in the web request | Easy to correlate, but timeouts can leave result ownership ambiguous | Holds request capacity while every selected page renders | Small, tightly bounded previews where the caller can tolerate failure as one unit |
| Asynchronous conversion with staged publication | Manifest can bind source, policy, page map, and verified outputs before exposure | Requires a queue, worker limits, status storage, and cleanup of abandoned staging objects | Freight packets with variable page complexity, retries, merge order, or split ranges |
| Render on every read | Repeats work and can produce different bytes after a renderer or policy change | Minimal derivative storage, but read latency and load become conversion-dependent | Ephemeral inspection where reproducibility is explicitly unnecessary |

The middle option carries more machinery, but its failure boundary matches the job: the web tier accepts intent, the worker performs bounded transformation, and publication happens only after completeness checks. The table is not a ranking. The other two options remain valid under narrower constraints.

**Limitation:** asynchronous staged publication is a poor fit when a caller genuinely needs one tiny, ephemeral result inside a single bounded request. It adds queue state, cleanup, manifest storage, and operational latency; for that narrow case, synchronous conversion is the clearer trade-off.

## The critical path is a manifest commit

A Node.js API can accept the command and expose operation status without performing CPU-heavy conversion in its event loop. The conversion worker may use any runtime; the interface matters more than language symmetry. Pass an immutable source reference plus an expected digest, never an arbitrary local path, and make the worker return candidate artifacts to staging. The publisher alone makes them discoverable. That separation does have a limit: it cannot compensate for a renderer whose output semantics are unknown, so policy qualification must include fixed test documents with page boxes, transparency, embedded fonts, annotations, and signed content, then compare page count and expected visual features before a new renderer or policy version is admitted.

Publish once.

The following Python models the security-sensitive portion after a sandboxed renderer has produced files. `render_pages` and `publish_atomically` are intentionally generic boundaries rather than product calls.

```python
from dataclasses import asdict, dataclass
from hashlib import sha256
from pathlib import Path
from typing import Callable


@dataclass(frozen=True)
class Artifact:
    page: int
    media_type: str
    byte_length: int
    sha256: str
    staging_key: str


def digest(path: Path) -> str:
    hasher = sha256()
    with path.open("rb") as stream:
        for chunk in iter(lambda: stream.read(1024 * 1024), b""):
            hasher.update(chunk)
    return hasher.hexdigest()


def build_and_publish(
    source_path: Path,
    expected_source_digest: str,
    selected_pages: list[int],
    policy_version: str,
    operation_id: str,
    render_pages: Callable[[Path, list[int]], list[tuple[int, Path, str, str]]],
    publish_atomically: Callable[[str, dict], None],
) -> dict:
    if len(selected_pages) != len(set(selected_pages)):
        raise ValueError("page selection contains duplicates")
    if any(page < 1 for page in selected_pages):
        raise ValueError("page numbers are one-based")
    if digest(source_path) != expected_source_digest:
        raise ValueError("source bytes do not match the accepted command")

    rendered = render_pages(source_path, selected_pages)
    artifacts = [
        Artifact(
            page=page,
            media_type=media_type,
            byte_length=path.stat().st_size,
            sha256=digest(path),
            staging_key=staging_key,
        )
        for page, path, media_type, staging_key in rendered
    ]
    if sorted(item.page for item in artifacts) != sorted(selected_pages):
        raise RuntimeError("renderer returned an incomplete or unexpected page set")

    manifest = {
        "operation_id": operation_id,
        "source_sha256": expected_source_digest,
        "selected_pages": selected_pages,
        "policy_version": policy_version,
        "signature_scope": "source_only",
        "artifacts": [asdict(item) for item in artifacts],
    }
    publish_atomically(operation_id, manifest)
    return manifest
```

This example contains a 1 MiB read buffer, not a claim about an acceptable upload size. Deployment limits belong in configuration and in the recorded policy because the right ceiling depends on memory isolation, renderer behavior, and the largest legitimate freight packet. Test the boundary with corrupt inputs, encrypted files, repeated requests, reordered pages, worker termination, and a publication failure after rendering but before manifest commit.

Observability should reconstruct one operation without inspecting document contents. Track queue delay, render duration, rejected-limit category, retry count, staged bytes, published bytes, and cleanup age by policy version. Alert on incomplete staging that outlives its retention window and on repeated digest mismatches; neither condition should quietly fall through to a fresh conversion.

## Merge and split semantics belong in the audit record

A split is a selection, and a merge is an ordered composition. Record both as ordered source references with page ranges, then calculate the digest of the produced document and any thumbnails. Do not overwrite the input packet after a dispatcher rearranges a bill of lading, proof of delivery, and exception photograph into a customer-facing bundle. The new bundle gets a new identity and a lineage record.

Access control must follow that lineage. A user authorized to see one delivery page is not automatically authorized to see every source used in a merged packet, and a cached thumbnail must be checked under the same effective document policy as its source. Signed URLs or opaque object keys do not replace authorization; they only change how a granted read is transported.

There is a practical cost consequence, although price is not the decision rule. Derivative count grows with selected pages, output formats, and policy versions, so retention and garbage collection need explicit ownership. Delete a derivative only when no published manifest references it and the audit retention policy permits deletion. Preserve the manifest longer when the organization needs to prove what was generated, even if the bulky preview objects have expired.

## Rejected option and the case where it works

This decision rejects direct, synchronous PDF-to-image conversion inside the Node.js request handler for the variable logistics workload described here. The rejection is about coupled failure: client deadlines, process memory, renderer isolation, retries, and publication state collapse into one request whose outcome may be unclear after a disconnect. It also makes merge and split lineage tempting to bury in transient application logs.

Synchronous conversion still has a valid use case. If inputs are strictly bounded, output is ephemeral, there is no signature or audit requirement, and failure can discard the entire result, a single request can be the smaller and clearer system. Write those bounds down and test them. Once the service must reproduce which source bytes and page order created a disputed preview, move the evidence out of request logs and into a durable manifest.

The decision, then, is to preserve signed originals, treat conversions as versioned derivatives, and publish only complete manifest-bound sets. Renderer choice can change later. The audit contract should not.

## References

- ISO, “ISO 32000-2:2020, Document management — Portable document format — Part 2: PDF 2.0”: https://www.iso.org/standard/75839.html
