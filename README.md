# Do two colors force arbitrarily long monochromatic sequences with prime gaps?

## Original statement

For every coloring of the positive integers with two available colors and every integer $k\ge 2$, is there a strictly increasing sequence of $k$ positive integers of one color such that each successive difference is prime?

## Source or original work

Open Problem Garden credits Bruce M. Landman and Aaron Robertson. Oscar Quester answered the question affirmatively in a preprint.

## Definitions and assumptions

Colors need not all be used. Only successive differences must be prime, and those differences may vary. The terms themselves need not be prime.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

2-accessibility of primes

https://web.archive.org/web/20260609001746id_/https://www.openproblemgarden.org/op/2_accessibility_of_primes

File SHA-256: 99d0918ce3b9d3533479fdd7a8986268f427d6529c63c20de7fd0bf3c9f8669c

Open Problem Garden, node 1797, Question and first paragraph of Discussion

Is the set of prime numbers 2-accessible?

A set $ S\subseteq \mathbb{N} $ is $ r $-accessible if for any $ r $-coloring of $ \mathbb{N} $, $ r\in \mathbb{N} $, there exist long monochromatic $ S $-diffsequences, i.e., for any $ k\in \mathbb{N}\backslash \{ 1\} $ there is a monochromatic sequence $ \{ x_1,x_2,\ldots ,x_k\} $ such that $ x_{i+1}-x_i\in S $, for all $ i\in \{ 1,\ldots ,k-1\} $.
