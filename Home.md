Welcome to the savitar wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Savitar Wiki</h1>
<p>Savitar helps a security team answer one question:</p>
<blockquote>
<p><strong>"Something suspicious showed up. What is connected to it, and what should we look at first?"</strong></p>
</blockquote>
<p>It looks at a map of an IT environment (computers, accounts, software flaws, known attackers, past incidents, warning signs), finds how things connect, scores each connection, and lists the most important first.</p>
<p>Savitar only analyzes information. It does not scan, attack, or change anything.</p>
<p>The project ships with a small made-up network so you can try everything immediately. It is a demo and is not connected to real systems.</p>
<h2>Where to start</h2>

If you want to... | Read
-- | --
Install it and see it work | Getting Started
Understand the big picture | How It Works
Understand the scores | Scoring
Use the web endpoints | API Reference
Understand repeating patterns | Pattern Detection
Change or extend the code | Development and Testing
Fix a problem or look up a word | Troubleshooting and FAQ


<h2>The four things it can do</h2>
<ol>
<li><strong>Find related items.</strong> Starting from one item (say, a suspicious file), list everything connected within a few steps.</li>
<li><strong>Find recurring patterns.</strong> Spot relationships that keep repeating (for example, the same account running on several exposed servers).</li>
<li><strong>Rank items.</strong> Given a list, put the ones that matter most at the top.</li>
<li><strong>Executive summary.</strong> The top patterns, with a single headline number each, for people who want the short version.</li>
</ol>
<h2>Key ideas in one minute</h2>
<ul>
<li>Every connection carries <strong>evidence</strong>: where it came from and when.</li>
<li>Every score is <strong>confidence × recency × impact</strong>, each between 0 and 1.</li>
<li>Results are <strong>deterministic</strong>: the same input always gives the same order.</li>
<li>Everything is explainable: each number can be traced to a named factor.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Project Savitar Wiki

Savitar helps a security team answer one question:

> **"Something suspicious showed up. What is connected to it, and what should we look at first?"**

It looks at a map of an IT environment (computers, accounts, software flaws, known attackers, past incidents, warning signs), finds how things connect, scores each connection, and lists the most important first.

Savitar only analyzes information. It does not scan, attack, or change anything.

The project ships with a small made-up network so you can try everything immediately. It is a demo and is not connected to real systems.

## Where to start

| If you want to... | Read |
|---|---|
| Install it and see it work | [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) |
| Understand the big picture | [[How It Works](https://claude.ai/chat/How-It-Works)](How-It-Works) |
| Understand the scores | [[Scoring](https://claude.ai/chat/Scoring)](Scoring) |
| Use the web endpoints | [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) |
| Understand repeating patterns | [[Pattern Detection](https://claude.ai/chat/Pattern-Detection)](Pattern-Detection) |
| Change or extend the code | [[Development and Testing](https://claude.ai/chat/Development-and-Testing)](Development-and-Testing) |
| Fix a problem or look up a word | [[Troubleshooting and FAQ](https://claude.ai/chat/Troubleshooting-and-FAQ)](Troubleshooting-and-FAQ) |

## The four things it can do

1. **Find related items.** Starting from one item (say, a suspicious file), list everything connected within a few steps.
2. **Find recurring patterns.** Spot relationships that keep repeating (for example, the same account running on several exposed servers).
3. **Rank items.** Given a list, put the ones that matter most at the top.
4. **Executive summary.** The top patterns, with a single headline number each, for people who want the short version.

## Key ideas in one minute

- Every connection carries **evidence**: where it came from and when.
- Every score is **confidence × recency × impact**, each between 0 and 1.
- Results are **deterministic**: the same input always gives the same order.
- Everything is explainable: each number can be traced to a named factor.