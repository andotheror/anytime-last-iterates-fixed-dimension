# Anytime Last Iterates in Fixed Dimension

Can the final iterate of a subgradient method with no preset stopping time attain optimal convergence rates in low dimension?

[Full text](https://andotheror.github.io/p/anytime-last-iterates-in-fixed-dimension.pdf) | [Paper page](https://andotheror.github.io/p/anytime-last-iterates-in-fixed-dimension.html) | [DOI](https://doi.org/10.5281/zenodo.22063038)

## Abstract

The standard horizon-free subgradient schedules, $\eta_t\asymp t^{-1/2}$ for convex objectives and $\eta_t\asymp t^{-1}$ under strong convexity, have last-iterate guarantees worse than the optimal rates by a logarithmic factor. Known matching examples use dimension growing with the horizon. We prove that this loss disappears in every fixed dimension for deterministic projected subgradient descent. The key is a pathwise conversion theorem for arbitrary positive and adaptive steps. On any suffix, the terminal objective can exceed the best suffix value by at most twice the suffix trajectory rank times the Lipschitz constant times the largest realized step length. The proof combines last exits from consecutive objective levels with a rank bound for obtuse vectors in a common open halfspace. Combining this conversion with suffix regret yields $O(dDL/\sqrt n)$ for $\eta_t=D/(L\sqrt t)$ on a domain of diameter $D$, and $O(dL^2/(\mu n))$ for both standard strongly convex schedules. Thus their horizon dependence is minimax optimal for every fixed dimension. The result complements recent dimension-free anytime impossibility and sharp horizon-tuned constant-step theory. It also gives data-dependent bounds in terms of trajectory rank and realized, rather than worst-case, step lengths.

## Contributions

- For every nonincreasing step sequence on a bounded domain, it gives a last-iterate bound from one suffix regret calculation.
- For $\eta_t=\alpha D/(L\sqrt t)$, it gives $(\alpha^{-1}+\alpha+4\alpha d)DL/\sqrt n$. In particular, the rate is $O_d(n^{-1/2})$ for every fixed $d$.
- For a $\mu$-strongly convex objective, both $\eta_t=1/(\mu t)$ and $\eta_t=2/\\{\mu(t+1)\\}$ give $O(dL^2/(\mu n))$. This removes the horizon logarithm left by existing last-iterate analyses of these standard schedules.

The result is deterministic. It does not extend mechanically to stochastic gradients because a realized noisy direction need not be a subgradient of the population objective. This boundary is substantive. Recent one-dimensional examples retain a logarithmic loss under general bounded-variance stochastic oracles.

## Keywords

subgradient methods, last iterate, anytime guarantees, convex optimization, fixed dimension, convergence rates

## Files

- `main_2026-08-12.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-12.pdf.ots`.
- `supplement_2026-08-12.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_2026-08-12.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-12.tex`, `references.bib`, `supplement_2026-08-12.tex`.
- also: `main_2026-08-12.bbl`, `supplement_2026-08-12.bbl`.
