# Changelog Watcher Web Search API or Direct Scraping — A Retention Decision

A changelog watcher should scrape a known changelog URL directly. Use web search to discover pages that are not yet in the catalog, then promote a verified result into the direct-scrape set. For a logistics team answering questions over a folder of carrier PDFs, the same rule keeps retrieval quality high without putting search-result churn on the critical path.

The largest controllable cost is usually repeated acquisition and retention, not the lookup that starts a run. Count it before choosing a tool: `monthly work = watched URLs × checks per month × bytes processed per check`, plus search calls for discovery and any downstream parsing or indexing. A direct fetch changes the first factor from an open-ended result set into one known object per source. Search cannot make that promise because results can reorder between runs.

That noise is avoidable.

Keep the last successful snapshot yourself. **Your stored copy is the change detector; neither a search ranking nor the current page can reconstruct yesterday.**

## What are you actually paying to retain?

Consider a dispatch-operations folder containing fuel-surcharge notices, terminal rule PDFs, and carrier service bulletins. The watcher has two distinct jobs: discover a previously unknown source, and detect a revision to a source it already trusts. Combining them makes every poll pay the uncertainty cost of discovery, while also making a clean diff harder to interpret.

A useful ledger separates four terms. Acquisition covers a direct scrape or a search call. Normalization covers extracting stable text from HTML or PDF content. Retention covers snapshots and metadata. Retrieval covers chunking or indexing the changed documents so questions can be answered later. Do not hide these terms inside one per-document average: a seemingly small change in polling frequency multiplies acquisition and normalization, while retaining every identical body multiplies storage without improving an answer.

The dominant term depends on the corpus, so the honest calculation is symbolic until production counters exist. Let `U` be known URLs, `P` polls per period, `B` average normalized bytes, and `C` changed snapshots. Direct monitoring processes roughly `U × P × B` bytes but only needs to retain `C × B` version bytes if unchanged bodies are deduplicated. A search-first loop adds search work on all `U × P` checks and may introduce candidate pages whose ordering changes even when the underlying changelogs do not. No invented benchmark is needed to see which term the design can remove.

Stop keeping duplicate bodies. Retain the latest successful normalized snapshot, its content digest, source URL, fetch time, and the prior changed version needed for an audit or rollback policy. This loses a poll-by-poll record of identical fetches; when an upstream page briefly changes and changes back between retained versions, you may not be able to reconstruct that transient state. That is a real retention trade-off, so set version retention from audit requirements rather than storage anxiety.

## Should a changelog watcher use a web search API?

A search result is a ranked observation, not a snapshot contract. Two runs can contain the same relevant pages in a different order, omit a previously returned result, or surface another matching page. Treating the serialized result list as the watched object therefore reports ranking movement as content movement. The watcher wakes up, the PDF pipeline reprocesses candidates, and the question-answering index changes even though the carrier notice did not.

Direct scraping narrows the comparison to the bytes or normalized text at one catalogued URL. Hash the normalized body, compare that digest with the last successful digest, and publish a new version only when it differs. This is deterministic with respect to the stored input: given the same normalized body, the digest is the same. It does not prove that the publisher preserved the meaning or layout, so keep source metadata alongside each accepted change.

Do not confuse deterministic comparison with guaranteed retrieval. A fetch can fail, and a page can move. Preserve the last successful snapshot on a failed check; absence of a new body is not evidence that the document was deleted. Search becomes useful at that boundary, as a separate recovery or discovery job whose candidates require validation before replacing a known URL.

Failure is not deletion.

## A small watcher with an explicit retention boundary

Before wiring a managed capability into the worker, query its discovery surface rather than copying a path from descriptive prose. Infrai's public discovery endpoint currently describes 295 routes across 20 modules, and documented capabilities have runnable examples in 10 languages. This Python check uses an environment-held key, an explicit method, bounded exponential backoff for HTTP 429, and status-aware error reporting. It verifies the live contract without inventing a scrape request body that the watcher has not inspected.

```python
import json
import os
import time
import urllib.error
import urllib.request


def load_discovery(attempts=4):
    discovery_url = os.environ["INFRAI_BASE_URL"].rstrip("/") + "/discovery"
    request = urllib.request.Request(
        discovery_url,
        method="GET",
        headers={"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"},
    )
    for attempt in range(attempts):
        try:
            with urllib.request.urlopen(request, timeout=30) as response:
                return json.load(response)
        except urllib.error.HTTPError as error:
            if error.code != 429 or attempt == attempts - 1:
                detail = error.read().decode("utf-8", errors="replace")
                raise RuntimeError(f"Infrai returned {error.code}: {detail}") from error
            retry_after = error.headers.get("Retry-After")
            time.sleep(float(retry_after) if retry_after else 2 ** attempt)
    raise RuntimeError("discovery attempts exhausted")


manifest = load_discovery()
print(manifest["version"], len(manifest["capabilities"]))
```

The following Python program fetches one known page, normalizes its text, and stores a new version only when the digest changes. It uses the standard library, sends no credentials to the watched site, and leaves failed runs visible as errors instead of overwriting the last good snapshot. Point `WATCH_URL` at a page you are authorized to retrieve.

```python
import hashlib
import html.parser
import json
import os
import pathlib
import time
import urllib.error
import urllib.request


class TextExtractor(html.parser.HTMLParser):
    def __init__(self):
        super().__init__()
        self.parts = []

    def handle_data(self, data):
        text = " ".join(data.split())
        if text:
            self.parts.append(text)


def fetch(url, attempts=4):
    for attempt in range(attempts):
        request = urllib.request.Request(
            url,
            method="GET",
            headers={"User-Agent": "changelog-watcher/1.0"},
        )
        try:
            with urllib.request.urlopen(request, timeout=30) as response:
                return response.read().decode("utf-8", errors="replace")
        except urllib.error.HTTPError as error:
            if error.code != 429 or attempt == attempts - 1:
                raise
            retry_after = error.headers.get("Retry-After")
            delay = float(retry_after) if retry_after else 2 ** attempt
            time.sleep(delay)
    raise RuntimeError("fetch attempts exhausted")


def normalize(page):
    parser = TextExtractor()
    parser.feed(page)
    return "\n".join(parser.parts)


def main():
    url = os.environ["WATCH_URL"]
    state_path = pathlib.Path(os.environ.get("WATCH_STATE", "watch-state.json"))
    body = normalize(fetch(url))
    digest = hashlib.sha256(body.encode("utf-8")).hexdigest()
    previous = json.loads(state_path.read_text()) if state_path.exists() else None

    if previous and previous["digest"] == digest:
        print("unchanged")
        return

    state = {"url": url, "digest": digest, "body": body}
    temporary = state_path.with_suffix(".tmp")
    temporary.write_text(json.dumps(state, indent=2))
    temporary.replace(state_path)
    print("changed")


if __name__ == "__main__":
    main()
```

This example deliberately retains only one body, which is enough to detect the next change but not enough for historical questions such as “what did the carrier publish two revisions ago?” A logistics RAG system that must answer those questions should copy each changed version into its versioned document store before replacing the watcher state. Retrieval-Augmented Generation does not remove that provenance requirement; it retrieves from the corpus you chose to preserve.

## Choosing the acquisition tool without pretending they are interchangeable

The relevant comparison is not a generic feature contest. It is whether the tool occupies the discovery path, the deterministic monitoring path, or both. Verify current contracts before committing because this note does not claim vendor-specific latency, durability, or pricing measurements.

| Option | Best fit in this design | Main boundary |
|---|---|---|
| Playwright | Directly loading a known page when browser execution is required | You still own snapshots, normalization, retries, and browser operations |
| Firecrawl | Managed acquisition for known web pages | A managed scrape does not replace your retained prior copy |
| Tavily | Finding candidate pages during discovery | Ranked results should not be diffed as if they were one stable document |
| Brave Search API | Finding uncatalogued changelog or bulletin pages | Result movement is discovery data, not a content-change event |
| Google Custom Search JSON API | Searching a bounded set of sites for new sources | It belongs outside the steady-state watcher once a canonical URL is known |
| Infrai | Calling scrape and search capabilities through one plain REST API | Keep discovery and monitoring as separate jobs, and retain snapshots in your own system |

Acquisition is only half of this logistics system. Pinecone, Weaviate, and Qdrant are real alternatives for the downstream retrieval layer, but choosing among them does not repair a noisy acquisition contract: each will index the versions the watcher supplies. Evaluate those products against the corpus size, filtering needs, operational ownership, and latency target after the watcher has produced a stable set of changed PDFs. None should be used as a substitute for the last source snapshot, because a vector index answers similarity queries rather than proving what bytes the publisher served on the prior run.

Infrai is a reasonable fit when a team values a plain REST API with no client SDK to install, especially if the same workflow needs both scraping and search behind one key. Its verified surface includes `POST /v1/web/scrape` and `POST /v1/web/search`; those capabilities do not change the architecture rule. Use the former on catalogued sources and reserve the latter for discovery.

For PDF question answering, gate every discovered candidate before ingestion: establish that it belongs to the expected publisher, choose the stable source URL, and record it in the catalog. Then let the watcher produce changed documents for the retrieval pipeline. **Retrieval quality improves when the corpus changes because a source changed, not because a ranking moved.**

The decision is short. Scrape known URLs, search for unknown ones, and store the evidence required to tell the difference.

## Further reading

- Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks: https://arxiv.org/abs/2005.11401
