# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Braun–Etzion–Vardy’s open problem on the maximum size of binary linear subspace codes

## Original statement

    Prove that for every nonnegative integer $n$, the maximum cardinality of a linear subspace code in $\mathbb F_2^n$ is $2^n$, or exhibit a nonnegative integer $n$ and a linear subspace code in $\mathbb F_2^n$ with exactly $2^{n+1}$ codewords.
    
    Theorem Six gives a code of size $2^n$ in every dimension by taking the spans of subsets of a basis and using symmetric difference on the basis subsets. Thus the assertion to prove is that every binary linear subspace code $\mathcal U$ in ambient dimension $n$ satisfies $|\mathcal U|\le 2^n$. A larger code would have cardinality $2^m$ for some $m\ge n+1$, and a subgroup of rank $n+1$ under the same code addition would give a counterexample of the prescribed size.

## Source or original work

    Michael Braun, Tuvi Etzion and Alexander Vardy, Linearity and Complements in Projective Space, first arXiv version, 2011. The first open problem in Section Five on page fifteen asks for the binary maximum or a counterexample of the specified size. The conjectured bound is discussed in Section Three on pages nine and ten.

## Definitions and assumptions

    For each nonnegative integer $n$, let $\mathcal P_2(n)$ be the set of all linear subspaces of $\mathbb F_2^n$. For $X,Y\in\mathcal P_2(n)$, write
    $$
    d_S(X,Y)=\dim X+\dim Y-2\dim(X\cap Y).
    $$
    A subset $\mathcal U\subseteq\mathcal P_2(n)$ is a linear subspace code if it contains the zero subspace $\{0\}$ and admits a binary operation $\boxplus\colon\mathcal U\times\mathcal U\to\mathcal U$ making it an abelian group with identity $\{0\}$. Every $X\in\mathcal U$ must satisfy $X\boxplus X=\{0\}$. The same operation must satisfy
    $$
    d_S(X\boxplus Y_1,X\boxplus Y_2)=d_S(Y_1,Y_2)
    $$
    for all $X,Y_1,Y_2\in\mathcal U$.
