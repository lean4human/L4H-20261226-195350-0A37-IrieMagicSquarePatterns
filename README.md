# Must every normal magic square contain one of four additive patterns on a single line?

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

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

A conjecture about any normal magic square satisfying one of four conditions

https://api.stackexchange.com/2.3/posts/519933/revisions?site=mathoverflow&todate=1798147665&filter=%21X%2Ae7ZtwXGmYxmriqOsSXO

Paper 6b300724236629317700916e / 3 / root

SHA-256: 429ca7d9066ed6fb20283a4db23de33d4c1be60955ab358d10e3125856f716b7

Tatsunori Irie, MathOverflow question 519933, revision twelve, Conjecture, the definition, the order bound and the full list of four alternatives.

Here, a normal magic square of order n is an n×n array that contains each of the integers 1, 2, ..., n² exactly once and in which every row, every column and both main diagonals have the same sum.
For any normal magic square whose order is at least 3, for at least one row, column or main diagonal, its set of numbers satisfies at least one of the following four conditions:
1. Two consecutive integers.
2. Three integers in arithmetic progression.
3. Three distinct integers $a,b,c$ such that $a+b=c$.
4. Four distinct integers $a,b,c,d$ such that $a+b=c+d$.
