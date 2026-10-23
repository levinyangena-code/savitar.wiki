<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scoring</h1>
<p>Version: <code>savitar-score-v1</code></p>
<p>Every result gets three numbers between 0 and 1, and the final score is their product:</p>
<pre><code>final = confidence x recency x impact
</code></pre>
<p>Higher means look at it sooner. Ties are broken by item name, A to Z, so the order never changes between runs.</p>
<h2>Confidence: how sure are we?</h2>
<pre><code>depth_factor = 0.9 ^ depth
diversity    = min(1, number_of_different_sources / 3)
hint         = average confidence_hint of the evidence (0.5 if none)

confidence = depth_factor x (0.6 + 0.4 x diversity) x (0.7 + 0.3 x hint)
</code></pre>
<ul>
<li><strong>Depth</strong>: each extra step loses 10%.</li>
<li><strong>Diversity</strong>: three different sources earn the full bonus.</li>
<li><strong>Hint</strong>: lets the reporting system say how sure it was.</li>
</ul>
<p>Example: depth 2, three sources, hint 0.9 gives 0.81 x 1.0 x 0.97 = <strong>0.7857</strong>.</p>
<h2>Recency: how fresh is it?</h2>
<pre><code>recency = 0.5 ^ (age_in_hours / half_life_hours)
</code></pre>
<p>The score halves every "half-life". The newest evidence on the item is used.</p>

Type | Half-life
-- | --
ioc | 1 day
vulnerability | 7 days
incident, actor | 30 days
asset, identity | 90 days


<h2>Changing the formulas</h2>
<p>If you change any formula, update <code>SCORING_MODEL_VERSION</code> in <code>evidence.py</code> so every result records which version produced it.</p></body></html><!--EndFragment-->
</body>
</html>