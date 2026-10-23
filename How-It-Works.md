<html>
<body>
<!--StartFragment--><html><head></head><body><h1>How It Works</h1>
<h2>The big picture</h2>
<p>Savitar keeps a <strong>graph</strong>: a set of <strong>nodes</strong> (things) joined by <strong>edges</strong> (relationships). Every edge carries <strong>evidence</strong> saying where the information came from and when.</p>
<pre><code>question  -&gt;  walk the graph  -&gt;  score what we find  -&gt;  sorted answer
</code></pre>
<h2>Nodes (the things)</h2>

Type | Meaning | Example
-- | -- | --
asset | A computer, server, or device | asset:web-prod-01
identity | A person or service account | id:svc-payments
vulnerability | A known software flaw | vuln:CVE-2026-1001
actor | A known attacker group | actor:TEMP-REVE
incident | A past security event | inc:2026-09-12
ioc | A warning sign (bad file, bad website) | ioc:sha256:deadbeef


<h2>Finding related items</h2>
<ol>
<li>Start at the item you named.</li>
<li>Look at its neighbors (step 1), then their neighbors (step 2), and so on up to <code>hops</code> steps.</li>
<li>Remember the shortest path to each item.</li>
<li>Score every item found (depth, evidence, type) and sort.</li>
</ol>
<p>Items found sooner count as more trustworthy.</p>
<h2>The sample network</h2>
<p>Built by <code>build_sample_graph(seed=42)</code>: <strong>20 nodes and 38 edges</strong>.</p>
<ul>
<li>6 assets: two public web servers and a database (payments), an HR app, a factory controller, a developer laptop</li>
<li>4 identities: two service accounts and two users</li>
<li>4 vulnerabilities, 2 attacker groups, 2 warning signs, 2 incidents</li>
<li>24 hand-written edges plus 14 random <code>related_to</code> edges (seeded, so repeatable)</li>
</ul>
<p>The app uses a fixed "today" of <strong>2026-10-23 12:00 UTC</strong>, so demo results do not change as real time passes.</p>
<h2>Cypher queries</h2>
<p><code>cypher.py</code> holds five example queries for graph databases such as Neo4j. The app does not run them. Notes:</p>
<ul>
<li>They assume helper functions named <code>savitar.confidence</code>, <code>savitar.recency</code>, and <code>savitar.impact</code> exist in the database.</li>
<li>Query 4 expects separate <code>TTP</code> nodes. The sample data stores attacker techniques as a list attribute instead, so it would return nothing on this data.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># How It Works

## The big picture

Savitar keeps a **graph**: a set of **nodes** (things) joined by **edges** (relationships). Every edge carries **evidence** saying where the information came from and when.

```
question  ->  walk the graph  ->  score what we find  ->  sorted answer
```

## Nodes (the things)

| Type | Meaning | Example |
|---|---|---|
| `asset` | A computer, server, or device | `asset:web-prod-01` |
| `identity` | A person or service account | `id:svc-payments` |
| `vulnerability` | A known software flaw | `vuln:CVE-2026-1001` |
| `actor` | A known attacker group | `actor:TEMP-REVE` |
| `incident` | A past security event | `inc:2026-09-12` |
| `ioc` | A warning sign (bad file, bad website) | `ioc:sha256:deadbeef` |

Each node has attributes, such as an asset's `criticality` and `exposed` flag, an identity's `privilege_score` and `mfa`, or a vulnerability's `cvss` and `in_kev`.

## Edges (the relationships)

| Relationship | Meaning |
|---|---|
| `affected_by` | An asset has a vulnerability |
| `runs_on` | An account runs on an asset |
| `authenticates_to` | An account logs in to an asset |
| `exploits` | An attacker uses a vulnerability |
| `observed_on` | A warning sign was seen on an asset |
| `contacted` | An asset talked to a bad site |
| `targeted` | An incident hit an asset |
| `attributed_to` | An incident was blamed on an attacker |
| `related_to` | Generic filler link (random, demo only) |

Edges can be followed in both directions when searching.

## Evidence

Every edge has an evidence record:

| Field | Meaning |
|---|---|
| `source` | Which sensor or system reported it |
| `timestamp` | When |
| `rule_version` | Which rule produced it (`rule-v1`) |
| `model_version` | Which scoring version (`savitar-score-v1`) |
| `confidence_hint` | How sure the source was (0 to 1) |

This makes every result auditable.

## The code

| File | Job |
|---|---|
| `graph.py` | Stores nodes and edges; builds the sample network |
| `evidence.py` | The evidence record and version names |
| `scoring.py` | The scoring math ([[Scoring](https://claude.ai/chat/Scoring)](Scoring)) |
| `queries.py` | Find related, find patterns, rank |
| `patterns.py` | Detects repeating relationships ([[Pattern Detection](https://claude.ai/chat/Pattern-Detection)](Pattern-Detection)) |
| `_determinism.py` | Tie-break rule so order is always the same |
| `api.py` | The web app ([[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)) |
| `cypher.py` | Five example queries for graph databases (reference only) |

## Finding related items

1. Start at the item you named.
2. Look at its neighbors (step 1), then their neighbors (step 2), and so on up to `hops` steps.
3. Remember the shortest path to each item.
4. Score every item found (depth, evidence, type) and sort.

Items found sooner count as more trustworthy.

## The sample network

Built by `build_sample_graph(seed=42)`: **20 nodes and 38 edges**.

- 6 assets: two public web servers and a database (payments), an HR app, a factory controller, a developer laptop
- 4 identities: two service accounts and two users
- 4 vulnerabilities, 2 attacker groups, 2 warning signs, 2 incidents
- 24 hand-written edges plus 14 random `related_to` edges (seeded, so repeatable)

The app uses a fixed "today" of **2026-10-23 12:00 UTC**, so demo results do not change as real time passes.

## Cypher queries

`cypher.py` holds five example queries for graph databases such as Neo4j. The app does not run them. Notes:

- They assume helper functions named `savitar.confidence`, `savitar.recency`, and `savitar.impact` exist in the database.
- Query 4 expects separate `TTP` nodes. The sample data stores attacker techniques as a list attribute instead, so it would return nothing on this data.