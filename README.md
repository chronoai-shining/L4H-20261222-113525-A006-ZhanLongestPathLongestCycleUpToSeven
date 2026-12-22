# A longest path and a longest cycle share at least k vertices when the connectivity k is at most seven

## Original statement

For every integer $k$ with $2\le k\le 7$, every longest path and every longest cycle in a finite simple $k$-connected graph have at least $k$ common vertices.

## Source or original work

Xingzhi Zhan, Intersection of a longest path and a longest cycle in a k-connected graph, arXiv preprint 2612.14683, version 1, December 2026. Section 1, Theorem 1, page 2, proved in Section 2, pages 2 to 7.

## Definitions and assumptions

Graphs are finite and simple. A graph is $k$-connected when it has more than $k$ vertices and deleting any set of fewer than $k$ vertices leaves a connected graph. A detour is a path whose length is maximum among all paths of the graph, and a cummerbund is a cycle whose length is maximum among all cycles of the graph. Common vertices are counted once each.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Intersection of a longest path and a longest cycle in a k-connected graph

https://arxiv.org/pdf/2612.14683v1

File SHA-256: 5fe28b8577a7fba52a5ae5070ace55afef3a0cd71cd6857eb61c60e9961b62af

Section 1, Theorem 1, page 2

Theorem 1. Let $k$ be an integer with $2 \le k \le 7$. If $P$ is a detour and $C$ a cummerbund in a $k$-connected graph, then $|V(P) \cap V(C)| \ge k$.
