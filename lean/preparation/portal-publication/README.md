# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the density of four ninths a weak jump for three-uniform hypergraphs?

## Original statement

    Is the density \(4/9\) in the weak-jump set \(A_3\) for three-uniform hypergraphs?

## Source or original work

    Benedict Randall Shaw, Minimal hypergraph non-jumps, arXiv:2506.09620v1 (2025). Question 4.4, Section 4, printed page 14.

## Definitions and assumptions

    Each hypergraph is finite and simple, and every edge contains exactly three vertices. Write \(d(G)=|E(G)|/\binom{|V(G)|}{3}\) for its edge density. Let \(A_3\) be the set of \(\alpha\in[0,1]\) for which there exists \(\beta>\alpha\) with the following property. For every sequence \((G_n)\) with \(|V(G_n)|\to\infty\) and \(\liminf_{n\to\infty}d(G_n)>\alpha\), there is a sequence of induced subhypergraphs \(H_n\subseteq G_n\) with \(|V(H_n)|\to\infty\) and \(\liminf_{n\to\infty}d(H_n)>\beta\). For the same \(\beta\), the assertion with \(\liminf_{n\to\infty}d(G_n)\ge\alpha\) must fail for at least one growing host sequence.
    
    Take all triples with one vertex in the first part and two in the second, with part proportions tending to \(1/3\) and \(2/3\). The density tends to \(4/9\), and induced subhypergraphs of growing order have limiting upper density at most \(4/9\). This construction witnesses failure of the non-strict assertion for every \(\beta>4/9\). At this density, membership in \(A_3\) is equivalent to the ordinary jump property asked about by Shaw.
