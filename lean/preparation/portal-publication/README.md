# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Must every normal magic square contain one of four additive patterns on a single line?

## Original statement

    For every integer $n\ge 3$ and every normal magic square of order $n$, does the following hold?
    
    At least one line contains at least one of the following patterns.
    
    1. Two consecutive values $a,a+1$.
    2. Three values $a<b<c$ with $a+c=2b$.
    3. Three distinct values $a,b,c$ with $a+b=c$.
    4. Four pairwise distinct values $a,b,c,d$ with $a+b=c+d$.
    
    All values in the chosen pattern must belong to that one line.

## Source or original work

    Tatsunori Irie proposed the conjecture on MathOverflow on December 23, 2026. Andrej Bauer edited the title. Irie specified the definition of a normal magic square in revision twelve.

## Definitions and assumptions

    A normal magic square of order $n$ is an $n\times n$ array using each integer from $1$ to $n^2$ exactly once. A line is a whole row, a whole column or either main diagonal. All $2n+2$ lines must have the same sum. The positions chosen on a line need not be adjacent.
