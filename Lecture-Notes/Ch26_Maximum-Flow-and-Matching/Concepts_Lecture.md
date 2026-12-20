# Chapter 26 — Maximum Flow and Matching

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20
>
> Introduction to Algorithms, Cormen, Leiserson, Rivest, and Stein, Ch 26; Introduction to Algorithms (4th ed.), Cormen, Leiserson, Rivest, and Stein, Ch 25

> **Learning Objectives:**
> 1. Define flow networks and flows through the capacity constraint and flow conservation, and convert problems with antiparallel edges or multiple sources and sinks into the standard form
> 2. Construct residual networks and augmenting paths to run the Ford-Fulkerson method step by step, and explain how backward residual edges cancel flow
> 3. Compute the net flow and capacity of a cut, prove that a flow is maximum with the max-flow min-cut theorem, and find a minimum cut
> 4. Explain why the Ford-Fulkerson method takes $`O(E\,|f^*|)`$ time with integer capacities and why the Edmonds-Karp algorithm finishes in $O(VE^2)$ time
> 5. Solve the maximum matching problem in bipartite graphs by converting it into a maximum-flow problem, and justify the conversion with the integrality theorem
> 6. Define the stable matching problem, trace the Gale-Shapley algorithm, and explain why its result is a stable matching that is optimal for the proposing side

---

## Table of Contents

- [1. Flow Networks](#1-flow-networks)
  - [1.1 The Maximum-Flow Problem](#11-the-maximum-flow-problem)
  - [1.2 Flow Networks and Flows](#12-flow-networks-and-flows)
  - [1.3 Example Network](#13-example-network)
  - [1.4 Antiparallel Edges and Multiple Sources and Sinks](#14-antiparallel-edges-and-multiple-sources-and-sinks)
- [2. The Ford-Fulkerson Method](#2-the-ford-fulkerson-method)
  - [2.1 Residual Networks](#21-residual-networks)
  - [2.2 Augmenting Paths](#22-augmenting-paths)
  - [2.3 Pseudocode](#23-pseudocode)
  - [2.4 Worked Example](#24-worked-example)
- [3. Cuts and the Max-Flow Min-Cut Theorem](#3-cuts-and-the-max-flow-min-cut-theorem)
  - [3.1 Net Flow and Capacity of a Cut](#31-net-flow-and-capacity-of-a-cut)
  - [3.2 The Max-Flow Min-Cut Theorem](#32-the-max-flow-min-cut-theorem)
  - [3.3 Finding a Minimum Cut](#33-finding-a-minimum-cut)
- [4. Running Time](#4-running-time)
  - [4.1 Running Time of the Ford-Fulkerson Method](#41-running-time-of-the-ford-fulkerson-method)
  - [4.2 The Edmonds-Karp Algorithm](#42-the-edmonds-karp-algorithm)
  - [4.3 Faster Algorithms](#43-faster-algorithms)
- [5. Bipartite Matching](#5-bipartite-matching)
  - [5.1 The Maximum Bipartite Matching Problem](#51-the-maximum-bipartite-matching-problem)
  - [5.2 Conversion to a Flow Network](#52-conversion-to-a-flow-network)
  - [5.3 The Integrality Theorem](#53-the-integrality-theorem)
  - [5.4 Worked Example](#54-worked-example)
- [6. Stable Matching](#6-stable-matching)
  - [6.1 The Stable Matching Problem](#61-the-stable-matching-problem)
  - [6.2 The Gale-Shapley Algorithm](#62-the-gale-shapley-algorithm)
  - [6.3 Worked Example](#63-worked-example)
  - [6.4 Termination and Stability](#64-termination-and-stability)
  - [6.5 A Result Optimal for the Proposing Side](#65-a-result-optimal-for-the-proposing-side)
- [7. Implementation](#7-implementation)
  - [7.1 The Edmonds-Karp Algorithm and a Minimum Cut](#71-the-edmonds-karp-algorithm-and-a-minimum-cut)
  - [7.2 Bipartite Matching](#72-bipartite-matching)
  - [7.3 The Gale-Shapley Algorithm](#73-the-gale-shapley-algorithm)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Flow Networks

### 1.1 The Maximum-Flow Problem

Consider shipping goods from a factory to a warehouse along a road network. Each road has a limit on how much it can carry per day, and at the intersections in between, goods that arrive do not pile up but all leave again. The problem of finding the largest amount that can be sent from the factory to the warehouse per day is the **maximum-flow problem**. The textbook treats every flow that is produced at one place and consumed at another, such as liquids through pipes, parts through assembly lines, current through electrical networks, and information through communication networks, with this one model.

This chapter covers the Ford-Fulkerson method for computing a maximum flow and its running time, and then the maximum matching problem in bipartite graphs, which maximum flow solves, and the stable matching problem, which takes the preferences of both sides into account. Graph representations, BFS, and DFS follow Sections 1 and 2 of Week 11.

### 1.2 Flow Networks and Flows

> **Definition:** A **flow network** is a directed graph $G = (V, E)$ in which each edge has a nonnegative capacity and two vertices called the source and the sink are designated.

The **capacity** $c(u, v) \geq 0$ of an edge $(u, v) \in E$ is the largest amount that can be sent along that edge, and a pair of vertices that is not an edge has $c(u, v) = 0$. The vertex where the flow starts is the **source** $s$, and the vertex where the flow arrives is the **sink** $t$. The textbook makes the following two assumptions about flow networks.

- There are no self-loops, and if an edge $(u, v)$ exists, the reverse edge $(v, u)$ does not. Cases that need a reverse edge are handled in Section 1.4.
- Every vertex $v$ lies on some path from $s$ through $v$ to $t$. Hence the graph is connected and $|E| \geq |V| - 1$.

> **Definition:** A **flow** is a function that assigns a real number $f(u, v)$ to each pair of vertices, satisfying the capacity constraint $0 \leq f(u, v) \leq c(u, v)$ for all $u, v \in V$ and flow conservation $`\sum_{v \in V} f(v, u) = \sum_{v \in V} f(u, v)`$ for every vertex $u$ other than $s$ and $t$.

The **capacity constraint** says that the amount sent along an edge is at least 0 and at most its capacity, and **flow conservation** says that the amount entering an intermediate vertex equals the amount leaving it. A pair that is not an edge has capacity 0, so its flow is also 0. The **value** of a flow $f$ is the amount leaving the source minus the amount entering it.

```math
|f| = \sum_{v \in V} f(s, v) - \sum_{v \in V} f(v, s)
```

Usually no edge enters the source, so the second sum is 0. The notation $|f|$ means the value of the flow, not an absolute value or a number of elements. The maximum-flow problem asks for a flow of largest value in a given flow network, that is, a **maximum flow**.

### 1.3 Example Network

Figure 1 is the example network used throughout this chapter. It goes from the source $s$ through the vertices $a, b, c, d$ to the sink $t$, and the number on each edge is its capacity.

```mermaid
flowchart LR
    s((s)) -->|10| a((a))
    s -->|8| b((b))
    a -->|4| b
    a -->|7| c((c))
    b -->|8| d((d))
    c -->|6| d
    c -->|9| t((t))
    d -->|4| t
```

*Figure 1. Example flow network with capacities*

Figure 2 shows one flow in this network, writing flow/capacity on each edge.

```mermaid
flowchart LR
    s((s)) -->|"10/10"| a((a))
    s -->|"0/8"| b((b))
    a -->|"4/4"| b
    a -->|"6/7"| c((c))
    b -->|"4/8"| d((d))
    c -->|"0/6"| d
    c -->|"6/9"| t((t))
    d -->|"4/4"| t
```

*Figure 2. A flow $`f`$ of value 10*

The flow on every edge is at most its capacity, so the capacity constraint holds. Flow conservation can be checked vertex by vertex. For example, 10 enters $a$ from $s$ while 4 leaves to $b$ and 6 to $c$, and 4 enters $d$ from $b$ and 0 from $c$ while 4 leaves to $t$. The value of the flow is $|f| = f(s, a) + f(s, b) = 10 + 0 = 10$. This flow is not maximum, and Section 2.2 shows how to raise its value to 11.

### 1.4 Antiparallel Edges and Multiple Sources and Sinks

Modeling a real problem can produce a network that does not meet the assumptions of Section 1.2. The textbook shows how to convert the following two cases into networks that meet them.

- **Antiparallel edges:** This is the case where $`(v_1, v_2)`$ and $`(v_2, v_1)`$ both exist between two vertices. Choose one of them, for example $`(v_1, v_2)`$, add a new vertex $v'$, and split it into two edges $`(v_1, v')`$ and $`(v', v_2)`$, each with the capacity of the original edge. The converted network has the same maximum flow as the original.
- **Multiple sources and multiple sinks:** This is the case with several sources $`s_1, \dots, s_m`$ and several sinks $`t_1, \dots, t_n`$. Adding edges of capacity $\infty$ from a new **supersource** $s$ to each $`s_i`$ and from each $`t_j`$ to a new **supersink** $t$ turns it into a problem with one source and one sink.

---

<br>

## 2. The Ford-Fulkerson Method

The Ford-Fulkerson method is the framework for maximum-flow algorithms that Ford and Fulkerson published in 1956 [1]. Starting from the flow of value 0, it repeatedly finds a path along which more flow can be sent and increases the flow along that path, until no such path remains. Because it does not fix a concrete way of finding the path, the textbook calls it a method rather than an algorithm. This section defines residual networks, in which the paths are sought, and augmenting paths, and Section 3 shows why the repetition stops at a maximum flow.

### 2.1 Residual Networks

Given a flow $f$, the amount that can still be sent from a vertex $u$ toward $v$ comes from two sources. If the edge $(u, v)$ exists, its remaining capacity $c(u, v) - f(u, v)$ can still be sent. If a flow $f(v, u)$ runs on the reverse edge $(v, u)$, returning that flow has the same effect as sending flow from $u$ toward $v$. Writing this as a formula gives the **residual capacity**.

```math
c_f(u, v) =
\begin{cases}
c(u, v) - f(u, v) & \text{if } (u, v) \in E \\
f(v, u) & \text{if } (v, u) \in E \\
0 & \text{otherwise}
\end{cases}
```

By the assumption of Section 1.2, $(u, v)$ and $(v, u)$ are never both in $E$, so the three cases do not overlap.

> **Definition:** Given a flow $f$, the **residual network** is the graph $`G_f = (V, E_f)`$ whose edges are all vertex pairs with positive residual capacity, each edge having its residual capacity as its capacity.

Each edge of $E$ produces at most two edges of $`G_f`$ (one forward and one backward), so $`|E_f| \leq 2|E|`$. A **forward residual edge** represents the capacity left on an original edge, and a **backward residual edge** represents flow that can be canceled. A residual network may have antiparallel edges, so it is not a flow network in the sense of Section 1.2, but flows on it are defined in the same way.

Table 1 gives the residual capacities produced by each edge for the flow $f$ in Figure 2. The saturated edges, that is, the edges whose flow equals their capacity, $(s, a)$, $(a, b)$, and $(d, t)$, have no forward residual edge and only a backward one.

| Edge $(u, v)$ | $f(u, v)$ / $c(u, v)$ | Forward $`c_f(u, v)`$ | Backward $`c_f(v, u)`$ |
|:-----|:-----|:-----|:-----|
| $(s, a)$ | 10 / 10 | 0 | 10 |
| $(s, b)$ | 0 / 8 | 8 | 0 |
| $(a, b)$ | 4 / 4 | 0 | 4 |
| $(a, c)$ | 6 / 7 | 1 | 6 |
| $(b, d)$ | 4 / 8 | 4 | 4 |
| $(c, d)$ | 0 / 6 | 6 | 0 |
| $(c, t)$ | 6 / 9 | 3 | 6 |
| $(d, t)$ | 4 / 4 | 0 | 4 |

*Table 1. Forward and backward residual capacities produced by each edge of the flow $`f`$*

Entries with residual capacity 0 do not become edges of $`G_f`$, so $`G_f`$ has 11 edges, one for each nonzero entry in the table.

If $`G_f`$ has a flow $f'$, the original flow can be increased by it. The **augmentation** $f \uparrow f'$ of the flow $f$ by $f'$ has the following value on an edge $(u, v) \in E$, and 0 on pairs that are not edges.

```math
(f \uparrow f')(u, v) = f(u, v) + f'(u, v) - f'(v, u)
```

The amount $f'(v, u)$ sent along a backward residual edge reduces the flow on the original edge $(u, v)$ by that much, which is called **cancellation**. Lemma 26.1 of the textbook shows that $f \uparrow f'$ is a flow in $G$ with value $|f \uparrow f'| = |f| + |f'|$.

### 2.2 Augmenting Paths

> **Definition:** An **augmenting path** is a simple path from $s$ to $t$ in the residual network $`G_f`$.

Every edge of an augmenting path $p$ has positive residual capacity, so the following amount of additional flow can be sent along $p$. This value is called the residual capacity of the path $p$.

```math
c_f(p) = \min\{c_f(u, v) : (u, v) \in p\}
```

The function $`f_p`$ that assigns $`c_f(p)`$ to each edge $(u, v)$ on the path and 0 to all other pairs is a flow in $`G_f`$ with value $`c_f(p) > 0`$ (Lemma 26.2 of the textbook). Hence, by the augmentation of Section 2.1, $`f \uparrow f_p`$ is a flow in $G$ with value $`|f| + c_f(p) > |f|`$ (Corollary 26.3).

In Table 1, $s \to b \to a \to c \to t$ is an augmenting path in $`G_f`$. Its residual capacity is $`\min\{8, 4, 1, 3\} = 1`$. Since $b \to a$ is the backward residual edge of the original edge $(a, b)$, sending 1 along this path lowers $f(a, b)$ from 4 to 3 and raises $f(s, b)$, $f(a, c)$, and $f(c, t)$ by 1 each. The 1 unit that went from $a$ to $b$ is returned, 1 unit is instead sent directly from $s$ to $b$, and the 1 unit thus left over at $a$ is sent through $c$ to $t$. The new flow has value 11.

### 2.3 Pseudocode

```text
FordFulkerson(G, s, t):
    for each edge (u, v) in E:
        f(u, v) ← 0
    while there is a path p from s to t in G_f:
        c_f(p) ← min { c_f(u, v) : (u, v) is in p }
        for each edge (u, v) in p:
            if (u, v) in E:
                f(u, v) ← f(u, v) + c_f(p)    // push along the edge
            else:
                f(v, u) ← f(v, u) - c_f(p)    // cancel flow
    return f
```

Each iteration finds one augmenting path in $`G_f`$; for each edge on the path, it increases that edge's flow if the edge is a forward residual edge and decreases the flow of the reverse edge if it is a backward residual edge. The way of finding an augmenting path is not fixed, and searching $`G_f`$ with DFS or BFS (Week 11, Section 2) suffices. As Section 4 shows, the choice of search determines the running time.

### 2.4 Worked Example

We apply the Ford-Fulkerson method to the network of Figure 1. Augmenting paths are found by DFS from $s$, visiting neighbors in alphabetical order. Table 2 shows the process.

| Iteration | Augmenting path $p$ | $`c_f(p)`$ | Flow changes | $\vert f \vert$ |
|:-----|:-----|:-----|:-----|:-----|
| 1 | $s \to a \to b \to d \to t$ | $`\min\{10, 4, 8, 4\} = 4`$ | Add 4 to $(s, a)$, $(a, b)$, $(b, d)$, $(d, t)$ | 4 |
| 2 | $s \to a \to c \to t$ | $`\min\{6, 7, 9\} = 6`$ | Add 6 to $(s, a)$, $(a, c)$, $(c, t)$ | 10 |
| 3 | $s \to b \to a \to c \to t$ | $`\min\{8, 4, 1, 3\} = 1`$ | Add 1 to $(s, b)$, $(a, c)$, $(c, t)$ and subtract 1 from $(a, b)$ | 11 |

*Table 2. Progress of the Ford-Fulkerson method finding augmenting paths with DFS*

The flow after iteration 2 is the flow $f$ of Figure 2, and iteration 3 is the augmenting path with cancellation seen in Section 2.2. Of the 4 units sent along $(a, b)$ in iteration 1, 1 unit is canceled in iteration 3. The DFS of iteration 3 reaches $c$ and, following alphabetical order, tries $c \to d$ first, but since $(d, t)$ is saturated there is nowhere further to go from $d$, so it backtracks and takes $c \to t$. Figure 3 is the flow $`f^*`$ after iteration 3.

```mermaid
flowchart LR
    s((s)) -->|"10/10"| a((a))
    s -->|"1/8"| b((b))
    a -->|"3/4"| b
    a -->|"7/7"| c((c))
    b -->|"4/8"| d((d))
    c -->|"0/6"| d
    c -->|"7/9"| t((t))
    d -->|"4/4"| t
```

*Figure 3. A maximum flow $`f^*`$ of value 11*

Now the only vertices reachable from $s$ in $`G_{f^*}`$ are $s, a, b, d$. From $s$, the remaining capacity 7 on $(s, b)$ reaches $b$, and from $b$, the backward residual edge reaches $a$ and the remaining capacity reaches $d$. However, $(a, c)$ and $(d, t)$ are saturated, so $c$ and $t$ cannot be reached. With no augmenting path the method stops, and Section 3 shows that the flow at that point is maximum.

---

<br>

## 3. Cuts and the Max-Flow Min-Cut Theorem

### 3.1 Net Flow and Capacity of a Cut

> **Definition:** A **cut** is a partition of the vertex set $V$ into two sets $S$ and $T = V - S$ such that $s \in S$ and $t \in T$, written $(S, T)$.

For a flow $f$, the **net flow** $f(S, T)$ across a cut $(S, T)$ and the **capacity** $c(S, T)$ of the cut are as follows.

```math
f(S, T) = \sum_{u \in S} \sum_{v \in T} f(u, v) - \sum_{u \in S} \sum_{v \in T} f(v, u)
```

```math
c(S, T) = \sum_{u \in S} \sum_{v \in T} c(u, v)
```

The net flow subtracts the flow returning from $T$ to $S$ from the flow going from $S$ to $T$, but the capacity adds only the capacities of edges going from $S$ to $T$. This asymmetry matters in the proof of Section 3.2.

Table 3 picks four cuts in the network of Figure 1 and computes their net flows for the flow $f$ of Figure 2 and the flow $`f^*`$ of Figure 3.

| $S$ | Edges from $S$ to $T$ | Edges from $T$ to $S$ | $c(S, T)$ | $f(S, T)$ | $`f^*(S, T)`$ |
|:-----|:-----|:-----|:-----|:-----|:-----|
| $`\{s\}`$ | $(s, a)$, $(s, b)$ | None | 18 | $10 + 0 = 10$ | $10 + 1 = 11$ |
| $`\{s, b\}`$ | $(s, a)$, $(b, d)$ | $(a, b)$ | 18 | $10 + 4 - 4 = 10$ | $10 + 4 - 3 = 11$ |
| $`\{s, a, b, d\}`$ | $(a, c)$, $(d, t)$ | $(c, d)$ | 11 | $6 + 4 - 0 = 10$ | $7 + 4 - 0 = 11$ |
| $`\{s, a, b, c, d\}`$ | $(c, t)$, $(d, t)$ | None | 13 | $6 + 4 = 10$ | $7 + 4 = 11$ |

*Table 3. Capacities and net flows of four cuts in the example network*

For every cut, the net flow equals the value of the flow. Lemma 26.4 of the textbook shows that this always holds. Summing (flow leaving $u$ $-$ flow entering $u$) over all vertices $u$ in $S$ gives $|f|$, because by flow conservation the term of every vertex other than $s$ is 0. In the same sum, the flow on each edge with both endpoints in $S$ is added once and subtracted once and disappears, so what remains is the flow from $S$ to $T$ minus the flow from $T$ to $S$, which is $f(S, T)$.

Moreover, the net flow is the flow from $S$ to $T$ (each at most its capacity) minus a nonnegative amount, so it cannot exceed the capacity of the cut. Hence the following holds (Corollary 26.5 of the textbook).

> **Key Point:** For any flow $f$ and any cut $(S, T)$, $|f| = f(S, T) \leq c(S, T)$. That is, the value of a flow is no larger than the capacity of any cut.

### 3.2 The Max-Flow Min-Cut Theorem

A cut of smallest capacity is called a **minimum cut**. By the inequality of Section 3.1, the value of a maximum flow is at most the capacity of a minimum cut. The following theorem shows that the two values are in fact equal.

> **Key Point:** **Max-flow min-cut theorem.** For a flow $f$ in a flow network $G$, the following three conditions are equivalent. (1) $f$ is a maximum flow. (2) The residual network $`G_f`$ contains no augmenting path. (3) $|f| = c(S, T)$ for some cut $(S, T)$.

The proof goes from (1) to (2), from (2) to (3), and from (3) to (1) (Theorem 26.6 of the textbook).

- **From (1) to (2):** If $`G_f`$ has an augmenting path $p$, then by Section 2.2 the value of $`f \uparrow f_p`$ exceeds $|f|$, so $f$ is not maximum.
- **From (2) to (3):** Let $S$ be the set of vertices reachable from $s$ in $`G_f`$ and let $T = V - S$. Since there is no augmenting path, $t \in T$ and $(S, T)$ is a cut. For a pair with $u \in S$ and $v \in T$, if $(u, v) \in E$ then $f(u, v) = c(u, v)$. Otherwise $`c_f(u, v) > 0`$ and $v$ would also be reachable from $s$. For the same reason, if $(v, u) \in E$ then $f(v, u) = 0$. If $f(v, u) > 0$, a backward residual edge $(u, v)$ would exist. Hence $f(S, T) = c(S, T)$, and by Section 3.1, $|f| = f(S, T) = c(S, T)$.
- **From (3) to (1):** By Section 3.1 the value of every flow is at most $c(S, T)$, and $|f|$ reaches that value, so $f$ is a maximum flow.

The Ford-Fulkerson method stops only when there is no augmenting path, so condition (2) holds, and by this theorem the flow at that point is a maximum flow. Also, a cut for which the equality of condition (3) holds is a minimum cut.

### 3.3 Finding a Minimum Cut

The proof of the theorem also tells how to find a minimum cut. After computing a maximum flow $f$, collect the vertices reachable from $s$ in $`G_f`$ by BFS or DFS; they form $S$, and the rest form $T$.

In the example of Section 2.4, $`S = \{s, a, b, d\}`$ and $`T = \{c, t\}`$. In Figure 3, the edges $(a, c)$ and $(d, t)$ from $S$ to $T$ are both saturated, and the edge $(c, d)$ from $T$ to $S$ carries flow 0. So $`c(S, T) = 7 + 4 = 11 = |f^*|`$, and no flow can have value greater than 11. Checking all 16 cuts of this network shows that this is the only cut of capacity 11. The capacity 6 of $(c, d)$ is not added to $c(S, T)$ because this edge goes from $T$ to $S$, so it does not increase the amount that can be sent from $S$ to $T$.

> **Caution:** A maximum flow need not be unique. The Edmonds-Karp algorithm of Section 4.2 finds a different maximum flow in the same network, with $f(s, b) = 4$ and $f(a, b) = 0$, but its value is also 11. What the theorem guarantees is that the value of a maximum flow equals the capacity of a minimum cut.

---

<br>

## 4. Running Time

### 4.1 Running Time of the Ford-Fulkerson Method

Assume that all capacities are integers. If the capacities are rational, multiplying all of them by the same number turns them into integers. With integer capacities, flows and residual capacities always remain integers, so $`c_f(p) \geq 1`$ and the value of the flow increases by at least 1 in each iteration. If $`f^*`$ denotes a maximum flow, there are at most $`|f^*|`$ iterations.

Finding an augmenting path in one iteration is one run of DFS or BFS on $`G_f`$, which takes $O(V + E) = O(E)$ time (by the assumption of Section 1.2, $|E| \geq |V| - 1$), and updating the flow along the path takes no more than $O(E)$. Hence, with integer capacities, the running time of the Ford-Fulkerson method is $`O(E\,|f^*|)`$.

This bound is bad when $`|f^*|`$ is large. In the network of Figure 4, the maximum flow is 2,000,000, sending 1,000,000 along each of $s \to u \to t$ and $s \to v \to t$. However, if the augmenting paths alternate between $s \to u \to v \to t$ and $s \to v \to u \to t$, which uses the backward residual edge $(v, u)$, the value grows by only 1 per iteration and the method iterates 2,000,000 times.

```mermaid
flowchart LR
    s((s)) -->|1000000| u((u))
    s -->|1000000| v((v))
    u -->|1| v
    u -->|1000000| t((t))
    v -->|1000000| t
```

*Figure 4. A network in which the number of iterations depends heavily on the choice of augmenting paths*

> **Caution:** With irrational capacities, the Ford-Fulkerson method may fail to terminate. With integer capacities it always terminates, but since the number of iterations can be proportional to the values of the capacities rather than to the number of bits of the input, $`O(E\,|f^*|)`$ alone does not guarantee polynomial time.

### 4.2 The Edmonds-Karp Algorithm

Edmonds and Karp showed that choosing, as the augmenting path, a path with the fewest edges in $`G_f`$ makes the number of augmentations $O(VE)$ regardless of the capacities [2]. It is a shortest path when every edge has length 1, so BFS (Week 11, Section 2.7) finds it, and the Ford-Fulkerson method implemented this way is called the **Edmonds-Karp algorithm**.

In the network of Figure 4, BFS first finds the two-edge paths $s \to u \to t$ and $s \to v \to t$, so it finishes in two augmentations. In the network of Figure 1, with BFS visiting neighbors in alphabetical order, it proceeds as in Table 4.

| Iteration | Augmenting path $p$ | Edges | $`c_f(p)`$ | $\vert f \vert$ |
|:-----|:-----|:-----|:-----|:-----|
| 1 | $s \to a \to c \to t$ | 3 | 7 | 7 |
| 2 | $s \to b \to d \to t$ | 3 | 4 | 11 |

*Table 4. Progress of the Edmonds-Karp algorithm finding augmenting paths with BFS*

It needs one iteration fewer than Table 2 with DFS, and the result is a maximum flow with $f(s, a) = 7$, $f(s, b) = 4$, and $f(a, b) = 0$. After iteration 2, the vertices reachable from $s$ are again $`\{s, a, b, d\}`$, so it gives the same minimum cut as Section 3.3.

The bound on the number of augmentations is proved in two steps (Lemma 26.7 and Theorem 26.8 of the textbook). Let $`\delta_f(s, v)`$ be the number of edges of a shortest path from $s$ to $v$ in $`G_f`$.

1. **Distances never decrease.** Every edge $(x, y)$ of $`G_f`$ satisfies $`\delta_f(s, y) \leq \delta_f(s, x) + 1`$. Augmenting along a shortest path $p$ removes some edges of $p$, and the only new edges are the reverses $(v, u)$ of edges $(u, v)$ on $p$. Since $p$ is a shortest path, $`\delta_f(s, u) = \delta_f(s, v) - 1`$, so the new edges also satisfy the inequality above with respect to the old distances. Hence along any path of the new residual network, the old distance grows by at most 1 per edge, so the new distance to every vertex is at least the old one.
2. **Each edge becomes critical at most $|V|/2$ times.** An edge $(u, v)$ of an augmenting path $p$ with $`c_f(u, v) = c_f(p)`$ is called a **critical edge**, and after the augmentation a critical edge disappears from the residual network. When $(u, v)$ is critical, $`\delta_f(s, v) = \delta_f(s, u) + 1`$. For this edge to reappear, $(v, u)$ must lie on an augmenting path for some later flow $f'$, so by step 1, $`\delta_{f'}(s, u) = \delta_{f'}(s, v) + 1 \geq \delta_f(s, v) + 1 = \delta_f(s, u) + 2`$. That is, each time $(u, v)$ becomes critical again, the distance to $u$ grows by at least 2, and this distance cannot exceed $|V| - 2$.

The vertex pairs that can be edges of a residual network are only the edges of $E$ and their reverses, so there are $O(E)$ of them, and each augmentation has at least one critical edge, so the total number of augmentations is $O(VE)$. Each iteration's BFS takes $O(E)$ time, so the running time of the Edmonds-Karp algorithm is $O(VE^2)$.

> **Key Point:** The number of iterations of the Ford-Fulkerson method depends on the rule for choosing augmenting paths. Choosing any path gives $`O(E\,|f^*|)`$ time with integer capacities, and choosing a path with the fewest edges by BFS gives $O(VE^2)$ time regardless of the capacities.

### 4.3 Faster Algorithms

The textbook covers, with the push-relabel method, which pushes excess flow at a vertex to its neighbors instead of using augmenting paths, an $O(V^2 E)$-time algorithm and its refinement, the $O(V^3)$-time relabel-to-front algorithm (Sections 26.4 and 26.5). The chapter notes of the textbook name the algorithm of Goldberg and Rao as the asymptotically fastest maximum-flow algorithm at the time of publication. Later, in 2022, Chen et al. published an algorithm that computes maximum flows and minimum-cost flows exactly in $`m^{1+o(1)}`$ time, where $m$ is the number of edges, on networks whose capacities are integers bounded polynomially [3].

---

<br>

## 5. Bipartite Matching

### 5.1 The Maximum Bipartite Matching Problem

A **matching** is, as defined in Week 14, Section 3.2, a set of edges that share no endpoint. A vertex touched by an edge of a matching $M$ is **matched** by $M$, and a vertex that is not is **unmatched**. A matching with the most elements is a **maximum matching**, which is distinguished from a maximal matching, to which no more edges can be added.

> **Definition:** A **bipartite graph** is an undirected graph whose vertex set can be partitioned into two disjoint sets $L$ and $R$ so that every edge joins a vertex of $L$ and a vertex of $R$.

> **[Discrete Mathematics]** As covered in discrete mathematics, a graph is bipartite if and only if it has no cycle of odd length. In a connected graph, BFS from one vertex makes every edge join vertices on the same level or on adjacent levels. If no edge joins two vertices on the same level, putting the even-level vertices in $L$ and the odd-level vertices in $R$ shows that the graph is bipartite, and if such an edge exists, an odd cycle arises.

As an application of bipartite matching, the textbook gives a set $L$ of machines and a set $R$ of tasks to be performed simultaneously, with an edge $(u, v)$ whenever machine $u$ can perform task $v$. A maximum matching gives work to as many machines as possible. In this section, as in the textbook, every vertex is assumed to have at least one incident edge.

### 5.2 Conversion to a Flow Network

For a bipartite graph $G = (V, E)$ with $V = L \cup R$, the corresponding flow network $G' = (V', E')$ is built as follows.

- Add a new source $s$ and a new sink $t$, and let $`V' = V \cup \{s, t\}`$.
- Let $E'$ consist of the edges from $s$ to every vertex of $L$, the edges of $E$ directed from $L$ toward $R$, and the edges from every vertex of $R$ to $t$.
- Give every edge of $E'$ capacity 1.

Since every vertex has an incident edge, $|E| \geq |V|/2$, and $|E'| = |E| + |V| \leq 3|E|$, so $|E'| = \Theta(E)$. Converting the input of one problem into the input of another and solving it with the other problem's algorithm in this way is the same idea as the reduction of Week 13, Section 2.4.

Matchings and flows correspond as follows (Lemma 26.9 of the textbook).

- **From a matching to a flow:** Setting $f(s, u) = f(u, v) = f(v, t) = 1$ for each edge $(u, v)$ of a matching $M$ and 0 on all other edges gives an integer-valued flow whose value is $|M|$. The edges of $M$ share no endpoint, so no edge exceeds capacity 1.
- **From a flow to a matching:** In an integer-valued flow $f$, collecting the edges from $L$ to $R$ with $f(u, v) = 1$ gives a matching. The only edge entering $u \in L$ is $(s, u)$ with capacity 1, so the flow leaving $u$ is also at most 1, and since the flow is integer-valued, that 1 leaves along a single edge. For the same reason, flow enters each vertex of $R$ along at most one edge. The net flow across the cut $`(L \cup \{s\}, R \cup \{t\})`$ is the size of the matching, so by Section 3.1, $|M| = |f|$.

### 5.3 The Integrality Theorem

The correspondence of Section 5.2 holds only for integer-valued flows. If a maximum-flow algorithm returned values such as $f(u, v) = 1/2$, they could not be turned into a matching. The following theorem removes this worry.

> **Key Point:** **Integrality theorem.** If all capacities are integers, the maximum flow $f$ produced by the Ford-Fulkerson method has an integer value $|f|$, and $f(u, v)$ is an integer for every pair of vertices.

The proof is by induction on the number of iterations. The initial flow is all 0, and if the flow and the capacities are integers, the residual capacities and $`c_f(p)`$ are integers, so the flow after augmentation is also integer-valued (the same argument as in Section 4.1). From this theorem, the size of a maximum matching in a bipartite graph $G$ equals the value of a maximum flow in $G'$ (Corollary 26.11 of the textbook). If some flow had a larger value than the flow corresponding to a maximum matching, the maximum flow found by the Ford-Fulkerson method would have at least that value and, by the integrality theorem, be integer-valued, so it would give a larger matching, a contradiction.

The running time is as follows. The size of a matching is at most $\min(|L|, |R|) = O(V)$, so $`|f^*| = O(V)`$, and substituting into $`O(E'\,|f^*|)`$ of Section 4.1 gives $O(VE)$. Problem 26-6 of the textbook covers how the Hopcroft-Karp algorithm, which finds many shortest augmenting paths at once, reduces this to $`O(\sqrt{V}\,E)`$.

### 5.4 Worked Example

Consider the bipartite graph with $`L = \{A, B, C, D\}`$, $`R = \{1, 2, 3, 4\}`$, and edges $`\{A, 1\}`$, $`\{A, 2\}`$, $`\{B, 1\}`$, $`\{C, 2\}`$, $`\{C, 3\}`$, $`\{D, 3\}`$, $`\{D, 4\}`$. Figure 5 is the corresponding flow network $G'$, in which every edge has capacity 1.

```mermaid
flowchart LR
    s((s)) --> A((A))
    s --> B((B))
    s --> C((C))
    s --> D((D))
    A --> r1((1))
    A --> r2((2))
    B --> r1
    C --> r2
    C --> r3((3))
    D --> r3
    D --> r4((4))
    r1 --> t((t))
    r2 --> t
    r3 --> t
    r4 --> t
```

*Figure 5. Flow network $`G'`$ corresponding to the example bipartite graph*

Finding augmenting paths by DFS from $s$, visiting the vertices of $L$ and of $R$ in name order, proceeds as follows.

1. $s \to A \to 1 \to t$: match A with 1.
2. $s \to B \to 1 \to A \to 2 \to t$: B's only neighbor 1 is already matched with A. The backward residual edge $1 \to A$ cancels A's match and A is rematched with 2, so the matching becomes $`\{A, 2\}`$, $`\{B, 1\}`$.
3. $s \to C \to 3 \to t$: C tries 2 first. For A, which holds 2, to move to 1, B, which holds 1, would have to move, but B has no other neighbor, so this search fails and C is matched with 3.
4. $s \to D \to 4 \to t$: D also tries 3 first, fails for the same reason, and is matched with 4.

The result $`\{A, 2\}`$, $`\{B, 1\}`$, $`\{C, 3\}`$, $`\{D, 4\}`$ matches every vertex, so it is a maximum matching. A matching in which every vertex is matched in this way is called a **perfect matching**. As in iteration 2, an augmenting path in bipartite matching alternates between edges from $L$ to $R$ (new matches) and backward residual edges from $R$ to $L$ (canceled matches).

---

<br>

## 6. Stable Matching

In the matchings of Section 5, there were no preferences about who is paired with whom. This section covers the case where each side ranks everyone on the other side. Gale and Shapley first presented this problem and its algorithm in a 1962 paper on college admissions [4], and the definitions and theorems of this section follow Section 25.2 of the fourth edition of the textbook [5].

### 6.1 The Stable Matching Problem

Consider assigning $n$ students to $n$ labs, one student per lab. Each student ranks all the labs, and each lab ranks all the students. An assignment is a matching that pairs students and labs one to one, a perfect matching in the complete bipartite graph with an edge between every student and every lab.

> **Definition:** A **blocking pair** is a student $x$ and a lab $y$ that are not paired with each other in a matching, such that $x$ prefers $y$ to its own partner and $y$ also prefers $x$ to its own partner.

> **Definition:** A **stable matching** is a perfect matching with no blocking pair.

A blocking pair has an incentive to ignore the assignment and pair up with each other, so it makes the assignment unstable. Traditionally explained with the metaphor of marriage, this problem is also called the stable-marriage problem. The fourth edition of the textbook gives the National Resident Matching Program, which assigns medical students in the United States to hospitals where they will work as residents, as the best-known real-world example.

Table 5 gives the preference lists of the students A, B, C, D and the labs W, X, Y, Z used in this section. Entries further to the left are preferred more.

| Student | Preference list | Lab | Preference list |
|:-----|:-----|:-----|:-----|
| A | W, Z, X, Y | W | C, B, A, D |
| B | Z, Y, X, W | X | B, A, C, D |
| C | W, Z, X, Y | Y | D, C, A, B |
| D | X, Z, W, Y | Z | D, B, C, A |

*Table 5. Preference lists of four students and four labs*

For example, the matching {(A, W), (B, X), (C, Y), (D, Z)} is not stable. C prefers W to its partner Y, and W also prefers C to its partner A, so (C, W) is a blocking pair.

### 6.2 The Gale-Shapley Algorithm

In the Gale-Shapley algorithm, one side (here the students) proposes and the other side (the labs) accepts or rejects. Every participant starts out free, with no partner. A free student proposes to the most preferred lab among those it has not yet proposed to. A free lab accepts the proposal, and a lab that already has a partner keeps whichever of its current partner and the new proposer it prefers. A dropped student becomes free again and proposes to the next lab on its list.

```text
GaleShapley(students, labs, rankings):
    every student and every lab is free
    while some student x is free:
        y ← first lab on x's list that x has not proposed to
        if y is free:
            x and y become engaged
        else if y ranks x higher than its partner x':
            y breaks the engagement with x', and x' becomes free
            x and y become engaged
        else:
            y rejects x, and x stays free
    return the engaged pairs
```

Once a lab receives a proposal, it has a partner from then on, and when it changes partners it always changes to a student it prefers more. Conversely, students propose from the front of their lists in order, so their partners move down to less preferred labs.

### 6.3 Worked Example

We run the Gale-Shapley algorithm with students proposing, using the preferences of Table 5. When several students are free, the student whose name comes first proposes first.

| Step | Proposal | Result | Free students |
|:-----|:-----|:-----|:-----|
| 1 | A → W | W is free, so it accepts | B, C, D |
| 2 | B → Z | Z is free, so it accepts | C, D |
| 3 | C → W | W prefers C to A, so it drops A and accepts C | A, D |
| 4 | A → Z | Z prefers its current partner B to A, so it rejects | A, D |
| 5 | A → X | X is free, so it accepts | D |
| 6 | D → X | X prefers its current partner A to D, so it rejects | D |
| 7 | D → Z | Z prefers D to B, so it drops B and accepts D | B |
| 8 | B → Y | Y is free, so it accepts | None |

*Table 6. Progress of the Gale-Shapley algorithm with students proposing*

The result is {(A, X), (B, Y), (C, W), (D, Z)}. That there is no blocking pair can be checked student by student. C is paired with its first choice W. W and Z, which A prefers to X, have as partners C and D, which they prefer to A; Z, which B prefers to Y, prefers D to B; and X, which D prefers to Z, prefers A to D. Hence this matching is a stable matching.

### 6.4 Termination and Stability

> **Key Point:** The Gale-Shapley algorithm always terminates, and its result is a stable matching. Hence a stable matching exists for any preference lists.

The proof follows Theorem 25.9 of the fourth edition of the textbook.

- **It terminates with a perfect matching.** Suppose some student $x$ has proposed to every lab on its list and is still free. A lab rejects or changes partners only when it has a partner, and once it has a partner it keeps having one, so all $n$ labs have partners. Then all $n$ students must also have partners, contradicting that $x$ is free. Hence a free student always has a lab left to propose to, and since each student proposes to each lab at most once, the algorithm ends with every student paired after at most $n^2$ proposals.
- **There is no blocking pair.** Suppose that in the result, student $x$ is paired with $y$ and prefers $y'$ to $y$. Since $x$ proposes in list order, it proposed to $y'$ before $y$. At that time $y'$ either rejected $x$, or accepted and later changed to a student it prefers more. A lab's partner changes only toward more preferred students, so the final partner of $y'$ is a student $y'$ prefers to $x$, and therefore $(x, y')$ is not a blocking pair.

**Running time.** Storing each lab's ranking of the students in an array lets two students be compared in constant time. Recording for each student the position on its list to propose to next and keeping the free students in a queue lets each proposal be handled in constant time. Building the rank arrays takes $O(n^2)$ time and there are $O(n^2)$ proposals, so the total running time is $O(n^2)$ (Corollary 25.10 of the fourth edition of the textbook). The input preference lists have size $2n^2$, so this is linear in the input size.

### 6.5 A Result Optimal for the Proposing Side

The pseudocode of Section 6.2 does not say which free student proposes. The following theorem shows that this choice does not affect the result (Theorem 25.11 and Corollary 25.13 of the fourth edition of the textbook).

> **Key Point:** Whatever order free students are chosen in, the Gale-Shapley algorithm returns the same stable matching. In this matching, every student is paired with the most preferred lab among the partners it can have in any stable matching, and every lab is paired with the least preferred student among the partners it can have in any stable matching.

The proof for the students is as follows. Suppose there is a stable matching that gives some student a partner it prefers to its partner in the result $M$. That student proposed to that lab before its partner in $M$, so during the algorithm there is a moment when a lab rejects or drops its own partner in some stable matching. Suppose that at the earliest such moment, lab $y$ rejects or drops student $x$ and takes student $x'$, and let $M'$ be a stable matching in which $(x, y)$ are partners. Before proposing to $y$, $x'$ was rejected by all the labs it prefers to $y$, and since this moment is the earliest, none of those labs is the partner of $x'$ in any stable matching. Hence $x'$ has no better partner than $y$ in any stable matching. In $M'$ the partner of $y$ is $x$, so the partner of $x'$ is not $y$, and $x'$ prefers $y$ to its partner in $M'$. Since $y$ also prefers $x'$ to $x$, $(x', y)$ is a blocking pair of $M'$, a contradiction. This proof puts no condition on the order in which free students are chosen, so every order of execution yields the same matching, in which every student gets the best partner possible.

The result for the labs follows from this. Suppose lab $y$ is paired with $x$ in $M$, and there is a stable matching $M'$ in which $y$ is paired with a student it prefers less than $x$. In $M'$ the partner of $y$ is not $x$, and $x$ got in $M$ the best possible partner $y$, so $x$ prefers $y$ to its own partner in $M'$; since $y$ also prefers $x$ to its partner in $M'$, $(x, y)$ is a blocking pair of $M'$, a contradiction.

With the preferences of Table 5 there are exactly two stable matchings. Students proposing gives {(A, X), (B, Y), (C, W), (D, Z)}, and labs proposing gives {(A, Y), (B, X), (C, W), (D, Z)}. When students propose, A and B get X and Y respectively, labs they prefer to the Y and X they get when labs propose. Conversely, labs X and Y get more preferred students (B for X, A for Y) when labs propose. Which side proposes decides who the result favors.

> **Caution:** In the stable-roommates problem, where people in a single set, not divided into two sides, pair up with each other, there are inputs for which no stable matching exists (Exercise 25.2-5 of the fourth edition of the textbook). The existence proof of Section 6.4 relies on the structure that separates the proposing side from the receiving side.

---

<br>

## 7. Implementation

The three code blocks of this section are written in Python 3, and the output of running them appended in order into one file is shown after each block.

### 7.1 The Edmonds-Karp Algorithm and a Minimum Cut

Edge capacities are represented as a dictionary of dictionaries. `cap[u][v]` is the capacity of the edge $(u, v)$, and `res[u][v]` is the residual capacity $`c_f(u, v)`$. Initially, forward residual capacities equal the capacities and backward residual capacities are 0. Unlike the pseudocode of Section 2.3, the code keeps no separate flow $f$ and updates only the residual capacities, and the flow on an original edge is obtained at the end as `cap[u][v] - res[u][v]`.

```python
from collections import deque


def edmonds_karp(cap, s, t):
    # cap[u][v]: capacity of edge (u, v); no antiparallel edges
    res = {u: dict(nbrs) for u, nbrs in cap.items()}
    for u, nbrs in cap.items():
        for v in nbrs:
            res.setdefault(v, {}).setdefault(u, 0)
    value = 0
    while True:
        parent = {s: None}                 # BFS tree in G_f
        q = deque([s])
        while q and t not in parent:
            u = q.popleft()
            for v, c in res[u].items():
                if c > 0 and v not in parent:
                    parent[v] = u
                    q.append(v)
        if t not in parent:                # no augmenting path
            return value, res
        path, v = [], t
        while parent[v] is not None:       # walk back from t
            path.append((parent[v], v))
            v = parent[v]
        b = min(res[u][v] for u, v in path)   # c_f(p)
        for u, v in path:
            res[u][v] -= b                 # use residual capacity
            res[v][u] += b                 # allow cancellation
        value += b


def min_cut_side(res, s):
    seen, stack = {s}, [s]
    while stack:
        u = stack.pop()
        for v, c in res[u].items():
            if c > 0 and v not in seen:
                seen.add(v)
                stack.append(v)
    return seen


cap = {'s': {'a': 10, 'b': 8}, 'a': {'b': 4, 'c': 7},
       'b': {'d': 8}, 'c': {'d': 6, 't': 9}, 'd': {'t': 4}}
value, res = edmonds_karp(cap, 's', 't')
flow = {u + v: cap[u][v] - res[u][v]
        for u in cap for v in cap[u]}
print('max flow:', value)
print('flow:', ' '.join(f'{e}={x}' for e, x in flow.items()))
print('S side:', sorted(min_cut_side(res, 's')))
```

```text
max flow: 11
flow: sa=7 sb=4 ab=0 ac=7 bd=4 cd=0 ct=7 dt=4
S side: ['a', 'b', 'd', 's']
```

The flow in the output matches the result of Table 4, and `S side` is $`S = \{s, a, b, d\}`$ of Section 3.3. `min_cut_side` collects the vertices reachable from $s$ in $`G_f`$ by DFS.

### 7.2 Bipartite Matching

The code builds $G'$ of Section 5.2 and calls `edmonds_karp` of Section 7.1. After computing a maximum flow, the edges from $L$ to $R$ whose residual capacity has become 0, that is, the edges with flow 1, form the matching.

```python
def max_matching(L, R, edges):
    cap = {'s': {u: 1 for u in L}}
    for u in L:
        cap[u] = {}
    for u, v in edges:
        cap[u][v] = 1                      # L -> R, capacity 1
    for v in R:
        cap[v] = {'t': 1}
    value, res = edmonds_karp(cap, 's', 't')
    pairs = [(u, v) for u, v in edges if res[u][v] == 0]
    return value, pairs


L, R = ['A', 'B', 'C', 'D'], [1, 2, 3, 4]
edges = [('A', 1), ('A', 2), ('B', 1), ('C', 2),
         ('C', 3), ('D', 3), ('D', 4)]
print(max_matching(L, R, edges))
```

```text
(4, [('A', 2), ('B', 1), ('C', 3), ('D', 4)])
```

The output matches the perfect matching of Section 5.4. In this graph B's only neighbor is 1, so there is only one perfect matching, and finding augmenting paths with BFS instead of DFS gives the same result.

### 7.3 The Gale-Shapley Algorithm

`prop` holds the preference lists of the proposing side and `recv` those of the receiving side. The ranks of the receiving side are stored in `rank` so that two proposers can be compared in constant time, `nxt` holds for each proposer the position to propose to next, and `free` keeps the free proposers in a queue (the $O(n^2)$ implementation of Section 6.4). `blocking_pairs` finds all blocking pairs of a given matching.

```python
def gale_shapley(prop, recv):
    rank = {r: {p: i for i, p in enumerate(lst)}
            for r, lst in recv.items()}
    nxt = {p: 0 for p in prop}             # next list position
    partner = {}                           # receiver -> proposer
    free = deque(sorted(prop))
    while free:
        p = free[0]
        r = prop[p][nxt[p]]                # best not yet proposed
        nxt[p] += 1
        q = partner.get(r)
        if q is None or rank[r][p] < rank[r][q]:
            partner[r] = p                 # r accepts p
            free.popleft()
            if q is not None:
                free.append(q)             # q becomes free
    return dict(sorted((p, r) for r, p in partner.items()))


def blocking_pairs(prop, recv, match):
    owner = {r: p for p, r in match.items()}
    pairs = []
    for p, lst in prop.items():
        for r in lst[:lst.index(match[p])]:   # r beats p's partner
            if recv[r].index(p) < recv[r].index(owner[r]):
                pairs.append((p, r))
    return pairs


prop = {'A': 'WZXY', 'B': 'ZYXW', 'C': 'WZXY', 'D': 'XZWY'}
recv = {'W': 'CBAD', 'X': 'BACD', 'Y': 'DCAB', 'Z': 'DBCA'}
print(gale_shapley(prop, recv))
print(gale_shapley(recv, prop))
print(blocking_pairs(prop, recv,
                     {'A': 'W', 'B': 'X', 'C': 'Y', 'D': 'Z'}))
```

```text
{'A': 'X', 'B': 'Y', 'C': 'W', 'D': 'Z'}
{'W': 'C', 'X': 'B', 'Y': 'A', 'Z': 'D'}
[('C', 'W')]
```

The first line is the result of Section 6.3. Since this code chooses free students in queue order, its order of proposals differs from Table 6 (D proposes before A, which C pushed out), but as the theorem of Section 6.5 says, the result is the same. The second line is the result with labs proposing, the other stable matching of Section 6.5, and the third line finds the blocking pair (C, W) of the matching in Section 6.1.

---

<br>

## Concept Applications

**Judgments by situation:** For each of the following situations, decide which concept or method to use.

| Situation | Judgment | Rationale |
|:-----|:-----|:-----|
| One must prove that a flow found is maximum. | Present a cut whose capacity equals the value of the flow. | The value of every flow is at most the capacity of every cut (Sections 3.1 and 3.2). |
| Compute a maximum flow in a network whose capacities are very large integers. | Use the Edmonds-Karp algorithm, which finds augmenting paths with BFS. | The number of augmentations is $O(VE)$, independent of the capacities (Section 4.2). |
| There are several supply points and several demand points. | Add a supersource and a supersink. | The maximum flow equals that of a problem with one source and one sink (Section 1.4). |
| Each applicant has available interview slots, and as many applicants as possible are interviewed, one per slot. | Treat it as a maximum matching in a bipartite graph and convert it to a flow network with capacity 1. | An integer-valued maximum flow corresponds to a maximum matching (Sections 5.2 and 5.3). |
| Both sides rank each other, and after the assignment no pair should want to move together. | Compute a stable matching with the Gale-Shapley algorithm. | A matching with no blocking pair always exists (Section 6.4). |
| A stable assignment most favorable to the students is needed. | Use the Gale-Shapley algorithm with students proposing. | It gives the stable matching optimal for the proposing side (Section 6.5). |

*Table 7. Choice of concept and method by situation*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| An augmenting path must use only edges of the original network $G$. | **F.** It is a path in the residual network $`G_f`$, so it can use backward residual edges, as iteration 3 of Table 2 does. |
| A maximum flow is always unique. | **F.** In the network of Figure 1, DFS and BFS find different maximum flows, though both have value 11 (Sections 3.3 and 4.2). |
| The capacity of a cut is the sum of the capacities of all edges between $S$ and $T$, regardless of direction. | **F.** Only the capacities of edges from $S$ to $T$ are added. |
| If all capacities are integers, the maximum flow found by the Ford-Fulkerson method is an integer on every edge. | **T.** This is the integrality theorem, on which solving bipartite matching with maximum flow relies. |
| The bound on the number of augmentations of the Edmonds-Karp algorithm does not depend on the size of the capacities. | **T.** The number of augmentations is $O(VE)$, a bound determined only by the numbers of vertices and edges. |
| The result of the Gale-Shapley algorithm can depend on the order in which free proposers are chosen. | **F.** It returns the same stable matching whatever the order (Section 6.5). |
| In a stable matching, every participant is paired with its first choice. | **F.** In the result of Section 6.3, A is paired with X, its third choice, yet there is no blocking pair. |

---

<br>

## Summary

| Concept | Key Summary |
|:--------|:-------------|
| Flow networks and flows | In a directed graph with capacities, a flow satisfies the capacity constraint and flow conservation, and its value is the net flow out of the source. |
| Standard form | Antiparallel edges are split by adding a new vertex, and multiple sources and sinks are joined to a supersource and a supersink by edges of infinite capacity to make one of each. |
| Residual networks | A forward residual edge represents remaining capacity, and a backward residual edge represents flow that can be canceled. |
| Augmenting paths | It is a simple path from $s$ to $t$ in the residual network, and the value of the flow increases by the smallest residual capacity on the path. |
| Ford-Fulkerson method | It repeats augmentation until no augmenting path remains, and it takes $`O(E\,\vert f^*\vert)`$ time with integer capacities. |
| Cuts | The net flow across every cut equals the value of the flow, and the capacity of a cut adds only the capacities of edges from $S$ to $T$, so it bounds the value of the flow. |
| Max-flow min-cut theorem | A flow being maximum, having no augmenting path, and having a value equal to the capacity of some cut are equivalent. |
| Finding a minimum cut | The set of vertices reachable from $s$ in the residual network of a maximum flow is the $S$ of a minimum cut. |
| Edmonds-Karp algorithm | Choosing augmenting paths with the fewest edges by BFS gives $O(VE)$ augmentations and a total running time of $O(VE^2)$. |
| Bipartite matching | An integer-valued maximum flow in the network with a source and a sink added and all capacities 1 is a maximum matching, computed in $O(VE)$ time. |
| Integrality theorem | If capacities are integers, the maximum flow found by the Ford-Fulkerson method is an integer on every edge. |
| Stable matching | It is a perfect matching with no blocking pair, and it always exists whatever the preference lists. |
| Gale-Shapley algorithm | Free members of one side propose in list order and the receiving side keeps only better proposals, producing a stable matching in $O(n^2)$ time. |
| Optimality for the proposing side | The result does not depend on the order of proposals, and it is the best stable matching for the proposing side and the worst for the receiving side. |

---

<br>

## Self-Check Questions

1. **Residual network:** In the network of Figure 1, for the flow (of value 4) after only iteration 1 of Table 2, list all edges of the residual network $`G_f`$ with their residual capacities. Also find the augmenting path that DFS from $s$ visiting neighbors in alphabetical order finds, and its residual capacity.

   <details>
   <summary>Answer</summary>

   The flow is 4 on $(s, a)$, $(a, b)$, $(b, d)$, $(d, t)$ and 0 on the other edges. The forward residual edges are $s \to a$ (6), $s \to b$ (8), $a \to c$ (7), $b \to d$ (4), $c \to d$ (6), $c \to t$ (9), and the backward residual edges are $a \to s$ (4), $b \to a$ (4), $d \to b$ (4), $t \to d$ (4). The saturated edges $(a, b)$ and $(d, t)$ have no forward residual edge. DFS finds $s \to a \to c \to t$, whose residual capacity is $`\min\{6, 7, 9\} = 6`$. This is iteration 2 of Table 2.

   </details>

2. **Capacity and net flow of a cut:** In the network of Figure 1, compute the capacity of the cut with $`S = \{s, a, c\}`$ and $`T = \{b, d, t\}`$, and check that the net flow across this cut for the flow $`f^*`$ of Figure 3 equals $`|f^*|`$.

   <details>
   <summary>Answer</summary>

   The edges from $S$ to $T$ are $(s, b)$, $(a, b)$, $(c, d)$, $(c, t)$, so $c(S, T) = 8 + 4 + 6 + 9 = 27$. There is no edge from $T$ to $S$. The net flow is $`f^*(s, b) + f^*(a, b) + f^*(c, d) + f^*(c, t) = 1 + 3 + 0 + 7 = 11 = |f^*|`$. The capacity 27 is larger than the minimum cut capacity 11, so this cut is not a minimum cut.

   </details>

3. **Proof of the max-flow min-cut theorem:** In the proof from (2) to (3), $S$ was the set of vertices reachable from $s$ in $`G_f`$. Explain why $f(v, u) = 0$ must hold when $u \in S$, $v \in T$, and $(v, u) \in E$.

   <details>
   <summary>Answer</summary>

   If $f(v, u) > 0$, the residual capacity is $`c_f(u, v) = f(v, u) > 0`$, so $`G_f`$ has a backward residual edge $(u, v)$. Since $u$ is reachable from $s$, $v$ also becomes reachable and $v \in S$, which contradicts the assumption $v \in T$. Hence every edge from $T$ to $S$ carries flow 0, the subtracted term of the net flow vanishes, and $f(S, T) = c(S, T)$.

   </details>

4. **Number of augmentations:** How many augmentations occur when the Edmonds-Karp algorithm is applied to the network of Figure 4? Compare this with the worst-case number of iterations of the Ford-Fulkerson method choosing augmenting paths arbitrarily.

   <details>
   <summary>Answer</summary>

   First, BFS finds the two-edge path $s \to u \to t$ and sends 1,000,000, and next it sends 1,000,000 along $s \to v \to t$. After that, every edge leaving $s$ is saturated and there is no augmenting path, so there are 2 augmentations. The three-edge path $s \to u \to v \to t$ is not chosen while shorter paths exist. Choosing augmenting paths arbitrarily can take up to 2,000,000 iterations, as in Section 4.1.

   </details>

5. **Capacities in bipartite matching:** In $G'$ of Section 5.2, explain why the maximum flow no longer represents a maximum matching if the edges from $s$ to $L$ have capacity 2 instead of 1.

   <details>
   <summary>Answer</summary>

   Flow 2 can enter $u \in L$, so even in an integer-valued flow, 1 unit each can leave $u$ toward two different vertices of $R$. Then the edges from $L$ to $R$ carrying flow 1 share the endpoint $u$, so they are not a matching. For example, in the graph of Section 5.4, A could take both 1 and 2. Capacity 1 on $(s, u)$ expresses the condition that each vertex is matched along at most one edge.

   </details>

6. **Maximum matching and cuts:** Find the size of a maximum matching in the bipartite graph with $`L = \{A, B, C\}`$, $`R = \{1, 2, 3\}`$, and edges $`\{A, 1\}`$, $`\{B, 1\}`$, $`\{C, 1\}`$, $`\{C, 2\}`$, $`\{C, 3\}`$. Also find a cut of $G'$ whose capacity equals that size, showing that the matching is maximum.

   <details>
   <summary>Answer</summary>

   $`\{A, 1\}`$, $`\{C, 2\}`$ is a matching of size 2. The only neighbor of both A and B is 1, so only one of them can be matched, and there is no matching of size 3. The size of a maximum matching is 2. In the cut $`S = \{s, A, B, 1\}`$, $`T = \{C, 2, 3, t\}`$, the only edges from $S$ to $T$ are $(s, C)$ and $(1, t)$, so $c(S, T) = 2$. $(C, 1)$ goes from $T$ to $S$ and is not added. By Section 3.1 every flow has value at most 2, and by Section 5.2 every matching corresponds to a flow of the same value, so every matching also has size at most 2.

   </details>

7. **Blocking pairs:** With the preferences of Table 5, find all blocking pairs of the matching {(A, Z), (B, Y), (C, W), (D, X)}.

   <details>
   <summary>Answer</summary>

   C and D are paired with their first choices W and X, so they form no blocking pair. W, which A prefers to Z, prefers its partner C to A, so (A, W) is not a blocking pair. Z, which B prefers to Y, has partner A, and in Z's list D, B, C, A, B comes before A, so (B, Z) is a blocking pair. The only blocking pair is (B, Z), and this matching is not stable.

   </details>

8. **Gale-Shapley trace:** There are students P, Q, R and labs X, Y, Z. Student P prefers X, Y, Z in that order, Q prefers X, Z, Y, and R prefers Y, X, Z, while lab X prefers Q, P, R, Y prefers P, R, Q, and Z prefers P, Q, R. Run the Gale-Shapley algorithm with students proposing in name order, and compare it with the result when labs propose. What do the two results tell about the stable matchings?

   <details>
   <summary>Answer</summary>

   With students proposing, it proceeds P → X (accepted), Q → X (X prefers Q to P, so it drops P), P → Y (accepted), R → Y (Y prefers P to R, so it rejects), R → X (X prefers Q to R, so it rejects), R → Z (accepted), giving {(P, Y), (Q, X), (R, Z)}. With labs proposing, X → Q (accepted), Y → P (accepted), Z → P (P prefers Y to Z, so it rejects), Z → Q (Q prefers X to Z, so it rejects), Z → R (accepted) give the same matching. By Section 6.5, the result with students proposing is the best stable matching for every student, and the result with labs proposing is the worst stable matching for every student. Since the two results are the same, this is the only stable matching for these preferences.

   </details>

---

<br>

## References

1. L. R. Ford and D. R. Fulkerson, "Maximal flow through a network," *Canadian Journal of Mathematics*, vol. 8, pp. 399-404, 1956. https://doi.org/10.4153/CJM-1956-045-5
2. J. Edmonds and R. M. Karp, "Theoretical improvements in algorithmic efficiency for network flow problems," *Journal of the ACM*, vol. 19, no. 2, pp. 248-264, Apr. 1972. https://doi.org/10.1145/321694.321699
3. L. Chen, R. Kyng, Y. P. Liu, R. Peng, M. Probst Gutenberg, and S. Sachdeva, "Maximum flow and minimum-cost flow in almost-linear time," arXiv:2203.00671, Mar. 2022. https://arxiv.org/abs/2203.00671
4. D. Gale and L. S. Shapley, "College admissions and the stability of marriage," *The American Mathematical Monthly*, vol. 69, no. 1, pp. 9-15, Jan. 1962. https://doi.org/10.1080/00029890.1962.11989827
5. T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 4th ed. Cambridge, MA, USA: MIT Press, 2022, sec. 25.2.
