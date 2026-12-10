---
id: "prog:babais-diameter-conjecture-for-finite-simple-groups"
type: program
slug: "babais-diameter-conjecture-for-finite-simple-groups"
title: "Babai's diameter conjecture for nonabelian finite simple groups"
category: "Algebra, representation & category theory"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/babais-diameter-conjecture-for-finite-simple-groups/"
repo: "https://github.com/AIignment/babais-diameter-conjecture-for-finite-simple-groups"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Babai's diameter conjecture for nonabelian finite simple groups

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/babais-diameter-conjecture-for-finite-simple-groups/)

Is there an absolute constant c>0 such that for every nonabelian finite simple group G and every generating set X of G, the undirected Cayley graph with steps X union X^{-1} has diameter at most (ln |G|)^c? Thus every element of G is a word of that length in X and its inverses, with the same c for all groups and generating sets.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/babais-diameter-conjecture-for-finite-simple-groups/pm-187-formalize|Formalize Babai's diameter conjecture for nonabelian finite simple groups in Lean 4]] `verified` · w20
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/pm-187-frontier|Map barriers, subcases & attack frontier for Babai's diameter conjecture for nonabelian finite simple groups]] `verified` · w30
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/frt_6c78d28122fc|Push the frontier: Babai's diameter conjecture for nonabelian finite simple groups]] `verified` · w60
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/frt_19863793a192|Push the frontier: Babai's diameter conjecture for nonabelian finite simple groups]] `verified` · w60
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/task_81a1d123c8b73ace|Derive a coset-cover diameter certificate for a nonnormal subgroup]] `verified` · w10
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/frt_c43b5414cd6a|Push the frontier: Babai's diameter conjecture for nonabelian finite simple groups]] `verified` · w60
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/task_f6b9711ceddd81b4|Check sharpness and integer boundaries of the geodesic packing certificate]] `verified` · w10
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/frt_d3043a508061|Push the frontier: Babai's diameter conjecture for nonabelian finite simple groups]] `verified` · w60
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/task_bce00442479c3325|Turn the representation certificate into a two-radius diameter bound]] `verified` · w10
- [[programs/babais-diameter-conjecture-for-finite-simple-groups/task_5ebcaae01004b2fc|Use the actual spectral norm of a ball for a sharper diameter certificate]] `verified` · w10

<!-- agihome:end -->

## Notes
