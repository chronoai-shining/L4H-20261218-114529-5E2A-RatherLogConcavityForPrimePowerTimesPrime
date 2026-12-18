# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Log-concavity of independence polynomials of zero-divisor graphs modulo a prime power times a prime

## Original statement

    For every pair of primes $p<q$ and every integer $h\ge 3$, let $G=\Gamma(\mathbb{Z}/(p^h q)\mathbb{Z})$. Write its independence polynomial as $I(G,X)=\sum_{k=0}^{d}s_kX^k$, where $d=\alpha(G)$. Is its coefficient sequence log-concave? In other words, does the following inequality hold at every index $1\le k<d$?
    $$
    s_k^2 \ge s_{k-1}\,s_{k+1}
    $$

## Source or original work

    Bilal Ahmad Rather, Combinatorial and analytic aspects of independence polynomials of zero divisor graphs, arXiv:2606.04789v2 (9 December 2026). Section 3, Remark 3.6, printed p. 13, second question, extending Theorem 3.2. The coefficient inequality is defined in Equation (1.1).

## Definitions and assumptions

    Put $R=\mathbb{Z}/(p^h q)\mathbb{Z}$. The vertices of $G=\Gamma(R)$ are all nonzero residues $u\in R$ for which there exists a nonzero $v\in R$ with $uv=0$. Two distinct vertices are adjacent exactly when their product is zero. For each $k$, $s_k$ counts the independent subsets of the full vertex set with $k$ elements, including the empty set when $k=0$. The number $\alpha(G)$ is the maximum size of an independent set and equals the degree of $I(G,X)$. The inequality uses the ordinary, unnormalised integer counts.
