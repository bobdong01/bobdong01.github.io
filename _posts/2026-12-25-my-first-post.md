<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tree Search with Different Kinds of Predictions</title>
<meta name="description" content="How much can a guess of unknown quality help when searching for a hidden vertex in a tree?">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body, {delimiters: [
    {left: '$$', right: '$$', display: true},
    {left: '$', right: '$', display: false}
  ]});"></script>
<style>
  body { max-width: 42rem; margin: 0 auto; padding: 3rem 1.25rem 5rem; background: #fff; color: #222;
         font: 1.125rem/1.65 Georgia, "Times New Roman", serif; }
  h1 { font-size: 1.9rem; line-height: 1.25; margin: 1.5rem 0 .4rem; }
  h2 { font-size: 1.3rem; line-height: 1.35; margin: 2.6rem 0 .6rem; }
  p { margin: 0 0 1.1rem; }
  a { color: #1a4f8b; }
  .meta { color: #666; font-size: .95rem; }
  .venue { margin: -.3rem 0 1rem; }
  .katex { font-size: 1.05em; }
  .katex-display { margin: 1.4rem 0; overflow-x: auto; overflow-y: hidden; padding: .2rem 0; }
</style>
</head>
<body>
<nav class="meta"><a href="/">Bob Dong</a></nav>
<main>
<h1>Tree Search with Different Kinds of Predictions</h1>
<p class="meta">December 2026</p>

<p>In the world of “algorithms with predictions”, we ask a simple question: if someone hands you a guess about the answer, and you do not know how good the guess is, how much can it help? A good algorithm should be fast when the guess is accurate, and should degrade gracefully as the guess gets worse.</p>

<h2>A warm-up: searching a sorted list</h2>

<p>Suppose you are looking for a number in a sorted list of $n$ numbers. Binary search finds it with about $\log_2 n$ comparisons. Now suppose a friend says “I think it is at position $\hat{t}$”, while the true position is $t$. Write $\eta = |t - \hat{t}|$ for the error of the guess. You can start at $\hat{t}$ and look at distance $1, 2, 4, 8, \dots$ until you have passed the target, then binary search inside the last interval. This classical idea of Bentley and Yao takes $O(\log \eta)$ comparisons. A perfect guess costs almost nothing, and a terrible one costs no more than ordinary binary search, up to a constant factor.</p>

<p>My two papers with Michael Dinitz ask what happens when the sorted list is replaced by a tree.</p>

<h2>Searching in a tree</h2>

<p>A tree is a connected graph with no cycles, so any two vertices are joined by exactly one path. One vertex $t$ is a hidden target. You may query a vertex $v$: if $v = t$ you are done, and otherwise you are told which neighbor of $v$ is the first step on the path from $v$ to $t$. A sorted list is the special case where the tree is a path, and a comparison tells you “left” or “right”.</p>

<p>The prediction is again a vertex $\hat{t}$, and its error is $\eta = \operatorname{dist}(t, \hat{t})$, the number of edges between the guess and the truth.</p>

<h2>Paper 1: Tree Search With Predictions</h2>
<p class="meta venue">NeurIPS 2026 · <a href="https://arxiv.org/abs/2605.27490">arXiv:2605.27490</a></p>

<p>One might hope for $O(\log \eta)$ queries again. This is false. In a complete binary tree there are about $2^{\eta}$ vertices within distance $\eta$ of the guess, and each answer can take only a few values, so a counting argument shows that $\Omega(\eta)$ queries are needed. The branching of the tree destroys the exponential savings.</p>

<p>So the answer must depend on the shape of the tree. The right measure turns out to be the <em>pathwidth</em> $k$, which says how far a tree is from being a path. A path has pathwidth $1$, a complete binary tree of height $h$ has pathwidth about $h/2$, and no tree on $n$ vertices has pathwidth more than $O(\log n)$. We give an algorithm that finds the target with</p>

$$O(k \log \eta)$$

<p>queries, and we prove that no algorithm can do better in general. For a path this recovers the sorted-list bound.</p>

<h2>Paper 2: Tree Search With Distributional Predictions</h2>
<p class="meta venue">Preprint, 2026 · <a href="https://arxiv.org/abs/2609.32260">arXiv:2609.32260</a></p>

<p>A single guessed vertex is a crude prediction. Often we know something softer: “the target is probably around here, perhaps over there”. So suppose the target is drawn at random from a distribution $p$ on the vertices. We do not know $p$, but we are given a predicted distribution $\hat{p}$.</p>

<p>Two quantities now matter. The first is the entropy $H(p)$, which measures how spread out the true distribution is. In a sorted list, about $H(p)$ comparisons are needed on average even if $p$ is known exactly. The second is the error $\eta$ of the prediction, measured by the earth mover’s distance between $p$ and $\hat{p}$: the least total distance that probability mass must travel along the tree to turn one distribution into the other.</p>

<p>We give an algorithm that uses</p>

$$O\big(H(p) + k \log \eta\big)$$

<p>queries in expectation, and we show this is optimal. The first term is the unavoidable cost of the randomness in the target. The second is the price of the prediction error, and it has the same form as in the first paper. The algorithm repeatedly queries a “weighted centroid”, a vertex that splits the predicted probability mass into balanced pieces, and then uses the algorithm from the first paper to finish the search near the boundary of what remains. The main new idea, which we call <em>boundary compression</em>, keeps that boundary small enough for the last step to be cheap.</p>

<p>The paper also studies a variant where one queries an edge rather than a vertex and learns on which side the target lies. There we obtain $O(k(\log \eta + \Delta))$ queries, where $\Delta$ is the largest degree of a vertex on the path from the guess to the target.</p>
</main>
</body>
</html>
