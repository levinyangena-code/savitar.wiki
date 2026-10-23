<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>Start the app (see <a href="https://claude.ai/chat/Getting-Started">Getting Started</a>), then open <strong>http://localhost:8000/docs</strong> for an interactive version of this page.</p>
<p>Base address: <code>http://localhost:8000</code>. All requests and answers use JSON. Send POST requests with the header <code>content-type: application/json</code>.</p>

Endpoint | Method | Purpose
-- | -- | --
/v1/find_related | POST | Items connected to one item
/v1/find_recurring_patterns | POST | Repeating relationships
/v1/rank_by_decision_relevance | POST | Rank a list of items
/v1/executive_summary | GET | Top patterns with a headline score
/healthz | GET | Is the app running?


<p><strong>Example</strong></p>
<pre><code class="language-bash">curl -s -X POST http://localhost:8000/v1/rank_by_decision_relevance \
  -H 'content-type: application/json' \
  -d '{"entity_ids":["asset:web-prod-01","vuln:CVE-2026-1001","id:svc-payments"]}'
</code></pre>
<p><strong>Answer:</strong> <code>{"count": N, "ranking": [...]}</code>. Each entry has <code>entity_id</code>, <code>entity_type</code>, <code>confidence</code>, <code>recency</code>, <code>impact</code>, <code>final</code>, <code>factors</code>, and <code>evidence</code>.</p>
<p>Things to know:</p>
<ul>
<li>Unknown item names are skipped silently, so <code>count</code> may be smaller than your list.</li>
<li>Here the evidence used is the item's links to <strong>incidents</strong>. An item with no incident links gets a neutral placeholder (source <code>"self"</code>, hint 0.5, timestamped "now"), so its recency is 1.0 and its confidence reflects zero depth.</li>
<li>The order does not depend on the order of your input list.</li>
</ul>
<hr>
<h2>GET /v1/executive_summary</h2>
<p>No inputs. Returns up to 20 patterns from the last 30 days with a plain headline number.</p>
<pre><code class="language-bash">curl -s http://localhost:8000/v1/executive_summary
</code></pre>
<p><strong>Answer</strong></p>
<pre><code class="language-json">{
  "generated_at": "2026-10-23T12:00:00+00:00",
  "count": 8,
  "patterns": [
    {"motif": "actor -- exploits --&gt; vulnerability", "occurrences": 3, "precision": 0.375,
     "headline_score": 0.375, "business_units": ["unknown"],
     "example_pairs": [["actor:TEMP-REVE", "vuln:CVE-2026-1001"]], "window_days": 30.0}
  ]
}
</code></pre>
<p><code>headline_score = precision x average impact</code> of the items at the receiving end of the example pairs (0.5 if there are none). Sorted highest first.</p>
<hr>
<h2>GET /healthz</h2>
<pre><code class="language-json">{"status": "ok", "graph_nodes": 20}
</code></pre>
<hr>
<h2>Limits to know</h2>
<ul>
<li>No login and no rate limiting. Do not expose the app to the internet.</li>
<li>Demo data only, with the clock fixed at 2026-10-23 12:00 UTC.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># API Reference

Start the app (see [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)), then open **http://localhost:8000/docs** for an interactive version of this page.

Base address: `http://localhost:8000`. All requests and answers use JSON. Send POST requests with the header `content-type: application/json`.

| Endpoint | Method | Purpose |
|---|---|---|
| `/v1/find_related` | POST | Items connected to one item |
| `/v1/find_recurring_patterns` | POST | Repeating relationships |
| `/v1/rank_by_decision_relevance` | POST | Rank a list of items |
| `/v1/executive_summary` | GET | Top patterns with a headline score |
| `/healthz` | GET | Is the app running? |

If a request breaks the rules below (wrong type, number out of range), the app answers with status **422** and explains what is wrong.

---

## POST /v1/find_related

Everything connected to one item, up to a number of steps away.

**Request**

| Field | Type | Default | Rules |
|---|---|---|---|
| `entity_id` | text | required | The item's name, e.g. `ioc:sha256:deadbeef` |
| `hops` | whole number | 3 | 1 to 6 |
| `filters` | object | `{}` | Optional; see below |

**Filters** (all optional, combined with AND): `type` (e.g. `"vulnerability"`), `business_unit` (e.g. `"payments"`), `exposed` (true/false), `in_kev` (true/false). Unknown filter names are ignored.

**Example**

```bash
curl -s -X POST http://localhost:8000/v1/find_related \
  -H 'content-type: application/json' \
  -d '{"entity_id":"ioc:sha256:deadbeef","hops":3,"filters":{"type":"vulnerability"}}'
```

**Answer**

```json
{
  "entity_id": "ioc:sha256:deadbeef",
  "count": 16,
  "results": [
    {
      "entity_id": "asset:web-prod-01",
      "entity_type": "asset",
      "depth": 1,
      "confidence": 0.8611,
      "recency": 0.9996,
      "impact": 1.0,
      "final": 0.860746,
      "factors": {"depth": 1, "evidence_count": 9, "node_type": "asset", "half_life_hours": 2160.0},
      "evidence": [{"source": "observed_on-sensor", "timestamp": "2026-10-23T09:36:00+00:00",
                    "rule_version": "rule-v1", "model_version": "savitar-score-v1",
                    "confidence_hint": 0.98}],
      "path": ["ioc:sha256:deadbeef", "asset:web-prod-01"]
    }
  ]
}
```

(The example shows one result and one of its evidence records. A real answer contains all 16 results, and each lists all of its evidence.) With the `type: vulnerability` filter in the curl example, the sample data returns 3 results.

- Results are sorted best first. At most 100 are returned.
- An unknown `entity_id` is not an error: you get `"count": 0` and an empty list.
- `path` shows the shortest chain from your item to the result.

---

## POST /v1/find_recurring_patterns

Relationship patterns that repeat within a time window. See [[Pattern Detection](https://claude.ai/chat/Pattern-Detection)](Pattern-Detection).

**Request**

| Field | Type | Default | Rules |
|---|---|---|---|
| `scope` | object | `{}` | Optional: `business_unit` and/or `type` |
| `window_days` | number | 30 | Greater than 0, up to 365 |

**Example**

```bash
curl -s -X POST http://localhost:8000/v1/find_recurring_patterns \
  -H 'content-type: application/json' \
  -d '{"scope":{"business_unit":"payments"},"window_days":60}'
```

**Answer**

```json
{
  "count": 8,
  "patterns": [
    {
      "motif": "asset -- affected_by --> vulnerability",
      "occurrences": 3,
      "precision": 1.0,
      "example_pairs": [["asset:web-prod-01", "vuln:CVE-2026-1001"]],
      "business_units": ["payments"],
      "window_days": 60.0
    }
  ]
}
```

At most 20 patterns are returned. The example shows the first of the 8 that the sample data produces for this request.

---

## POST /v1/rank_by_decision_relevance

You supply a list of items; you get them back ranked.

**Request**

| Field | Type | Rules |
|---|---|---|
| `entity_ids` | list of text | 1 to 500 items |

**Example**

```bash
curl -s -X POST http://localhost:8000/v1/rank_by_decision_relevance \
  -H 'content-type: application/json' \
  -d '{"entity_ids":["asset:web-prod-01","vuln:CVE-2026-1001","id:svc-payments"]}'
```

**Answer:** `{"count": N, "ranking": [...]}`. Each entry has `entity_id`, `entity_type`, `confidence`, `recency`, `impact`, `final`, `factors`, and `evidence`.

Things to know:

- Unknown item names are skipped silently, so `count` may be smaller than your list.
- Here the evidence used is the item's links to **incidents**. An item with no incident links gets a neutral placeholder (source `"self"`, hint 0.5, timestamped "now"), so its recency is 1.0 and its confidence reflects zero depth.
- The order does not depend on the order of your input list.

---

## GET /v1/executive_summary

No inputs. Returns up to 20 patterns from the last 30 days with a plain headline number.

```bash
curl -s http://localhost:8000/v1/executive_summary
```

**Answer**

```json
{
  "generated_at": "2026-10-23T12:00:00+00:00",
  "count": 8,
  "patterns": [
    {"motif": "actor -- exploits --> vulnerability", "occurrences": 3, "precision": 0.375,
     "headline_score": 0.375, "business_units": ["unknown"],
     "example_pairs": [["actor:TEMP-REVE", "vuln:CVE-2026-1001"]], "window_days": 30.0}
  ]
}
```

`headline_score = precision x average impact` of the items at the receiving end of the example pairs (0.5 if there are none). Sorted highest first.

---

## GET /healthz

```json
{"status": "ok", "graph_nodes": 20}
```

---

## Limits to know

- No login and no rate limiting. Do not expose the app to the internet.
- Demo data only, with the clock fixed at 2026-10-23 12:00 UTC.