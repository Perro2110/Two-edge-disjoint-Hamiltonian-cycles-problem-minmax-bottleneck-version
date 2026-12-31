# Double Ring

Given a complete undirected graph with a cost on every edge, find two Hamiltonian cycles that share no edge, so that the more expensive of the two costs as little as possible.

A Hamiltonian cycle visits every node exactly once and returns to the start.

## The models

Written in Mosel for FICO Xpress, one step at a time:

| File | Approach |
|---|---|
| [`progetto.mos`](progetto.mos) | binary linear model of the two cycles. Nothing prevents a "cycle" from being several separate loops |
| [`progetto2.mos`](progetto2.mos) | adds the Miller-Tucker-Zemlin constraints, which rule out separate loops |
| [`progetto3.mos`](progetto3.mos) | solves for one cycle, then looks for a second one that fits, and adds a cut when there is none |
| [`test.pro`](test.pro) | a brute-force version in Prolog with CLP(FD), for five nodes |

How they work, in short: edge (i, j) can be used by at most one cycle, in one direction. The second cycle is asked to cost at least as much as the first, and its cost is minimised.

## Data

[`grafo.dat`](grafo.dat) has the number of nodes `N` and the cost matrix `COSTS`. The example has six nodes in two groups of three: edges inside a group cost 1, edges between groups cost 100.

## Run

Open a `.mos` file in Xpress and run it from the folder with `grafo.dat`. It also draws the two cycles.

## Authors

Marco Perrotta and [KingllamaTheIII](https://github.com/KingllamaTheIII).
