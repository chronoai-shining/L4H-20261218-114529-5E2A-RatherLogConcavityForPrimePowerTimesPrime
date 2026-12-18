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

## Source attribution

Authors: Bilal Ahmad Rather

Location: arXiv:2606.04789v2, Section 3, Remark 3.6, printed p. 13, second question, extending the log-concavity result of Theorem 3.2 to exponents at least three.

Bilal Ahmad Rather posed the coefficient question in Remark 3.6 and established the exponent-two case in Theorem 3.2. Theorem 3.4 gives the general polynomial formula. The fixed evidence reviewed for this packet contains no full proof or counterexample for the coefficient question.

Previous manuscript commit: `7ed18d3622e634604a52c86dafaed7db066f3a9c`

## 中文题名

模数为素数幂与另一素数之积的零因子图的独立多项式系数对数凹性

## 中文题面

对任意素数 $p<q$ 和任意整数 $h\ge 3$，令 $G=\Gamma(\mathbb{Z}/(p^h q)\mathbb{Z})$。将其独立多项式写成 $I(G,X)=\sum_{k=0}^{d}s_kX^k$，其中 $d=\alpha(G)$。其系数序列是否对数凹？也就是说，对每个满足 $1\le k<d$ 的下标，下式是否成立？
$$
s_k^2 \ge s_{k-1}\,s_{k+1}
$$

## 中文假设

令 $R=\mathbb{Z}/(p^h q)\mathbb{Z}$。图 $G=\Gamma(R)$ 的顶点为所有满足下述条件的非零剩余类 $u\in R$，即存在非零的 $v\in R$ 使 $uv=0$。两个不同的顶点相邻当且仅当它们的乘积为零。对每个 $k$，$s_k$ 是全体顶点中大小为 $k$ 的独立子集的数目，其中 $k=0$ 时计入空集。$\alpha(G)$ 是独立集的最大大小，等于 $I(G,X)$ 的次数。不等式直接使用未经归一化的整数计数。

## 中文来源说明

Bilal Ahmad Rather，《Combinatorial and analytic aspects of independence polynomials of zero divisor graphs》（零因子图独立多项式的组合与分析性质），arXiv:2606.04789v2（2026 年 12 月 9 日）。第 3 节，印刷页第 13 页，注记 3.6 的第二个问题，推广定理 3.2。系数不等式的定义见式 (1.1)。
