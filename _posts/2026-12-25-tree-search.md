---
title: "Tree Search with Different Kinds of Predictions"
---

In the world of “algorithms with predictions”, we ask a simple question: if someone hands you a guess about the answer, and you do not know how good the guess is, how much can it help? A good algorithm should be fast when the guess is accurate, and should degrade gracefully as the guess gets worse.

## A warm-up: searching a sorted list

Suppose you are looking for a number in a sorted list of $$n$$ numbers. Binary search finds it with about $$\log_2 n$$ comparisons. Now suppose a friend says “I think it is at position $$\hat{t}$$”, while the true position is $$t$$. Write $$\eta = \lvert t - \hat{t} \rvert$$ for the error of the guess. You can start at $$\hat{t}$$ and look at distance $$1, 2, 4, 8, \dots$$ until you have passed the target, then binary search inside the last interval. This classical idea of Bentley and Yao takes $$O(\log \eta)$$ comparisons. A perfect guess costs almost nothing, and a terrible one costs no more than ordinary binary search, up to a constant factor.

My two papers with Michael Dinitz ask what happens when the sorted list is replaced by a tree.

## Searching in a tree

A tree is a connected graph with no cycles, so any two vertices are joined by exactly one path. One vertex $$t$$ is a hidden target. You may query a vertex $$v$$: if $$v = t$$ you are done, and otherwise you are told which neighbor of $$v$$ is the first step on the path from $$v$$ to $$t$$. A sorted list is the special case where the tree is a path, and a comparison tells you “left” or “right”.

The prediction is again a vertex $$\hat{t}$$, and its error is $$\eta = \operatorname{dist}(t, \hat{t})$$, the number of edges between the guess and the truth.

## Paper 1: Tree Search With Predictions

NeurIPS 2026 (Poster) · [arXiv:2605.27490](https://arxiv.org/abs/2605.27490)

One might hope for $$O(\log \eta)$$ queries again. This is false. In a complete binary tree there are about $$2^{\eta}$$ vertices within distance $$\eta$$ of the guess, and each answer can take only a few values, so a counting argument shows that $$\Omega(\eta)$$ queries are needed. The branching of the tree destroys the exponential savings.

So the answer must depend on the shape of the tree. The right measure turns out to be the *pathwidth* $$k$$, which says how far a tree is from being a path. A path has pathwidth $$1$$, a complete binary tree of height $$h$$ has pathwidth about $$h/2$$, and no tree on $$n$$ vertices has pathwidth more than $$O(\log n)$$. We give an algorithm that finds the target with

$$
O(k \log \eta)
$$

queries, and we prove that no algorithm can do better in general. For a path this recovers the sorted-list bound.

## Paper 2: Tree Search With Distributional Predictions

ICLR 2027 · [arXiv:2609.32260](https://arxiv.org/abs/2609.32260)

A single guessed vertex is a crude prediction. Often we know something softer: “the target is probably around here, perhaps over there”. So suppose the target is drawn at random from a distribution $$p$$ on the vertices. We do not know $$p$$, but we are given a predicted distribution $$\hat{p}$$.

Two quantities now matter. The first is the entropy $$H(p)$$, which measures how spread out the true distribution is. In a sorted list, about $$H(p)$$ comparisons are needed on average even if $$p$$ is known exactly. The second is the error $$\eta$$ of the prediction, measured by the earth mover’s distance between $$p$$ and $$\hat{p}$$: the least total distance that probability mass must travel along the tree to turn one distribution into the other.

We give an algorithm that uses

$$
O\big(H(p) + k \log \eta\big)
$$

queries in expectation, and we show this is optimal. The first term is the unavoidable cost of the randomness in the target. The second is the price of the prediction error, and it has the same form as in the first paper. The algorithm repeatedly queries a “weighted centroid”, a vertex that splits the predicted probability mass into balanced pieces, and then uses the algorithm from the first paper to finish the search near the boundary of what remains. The main new idea, which we call *boundary compression*, keeps that boundary small enough for the last step to be cheap.

The paper also studies a variant where one queries an edge rather than a vertex and learns on which side the target lies. There we obtain $$O(k(\log \eta + \Delta))$$ queries, where $$\Delta$$ is the largest degree of a vertex on the path from the guess to the target.
