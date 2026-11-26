+++
id = "decc193a"
title = "The working representation stores the lower grade"
created = 2026-11-17T18:19:22Z
updated = 2026-11-19T10:17:18Z
tags = ["ga/model"]
aliases = ["dual picture", "working representation"]
+++

# The working representation stores the lower grade

Every conformal object has two representatives:

- the **direct** blade $A$, built by wedging conformal points $X_i$ on the
  object (plus $e_oo$ for flats), whose **outer-product null space (OPNS)** is
  ${X : X and A = 0}$;
- the **dual** blade $O = A^*$ ([[d32870e7|Hodge dual]]), built by dualising $A$
  or by wedging grade-1 constraint vectors ([[220225e1|Meet in CGA]]), whose
  **inner-product null space (IPNS)** is ${X : X dot O = 0}$.

The library stores whichever of the two representatives has the lower grade:

| object | direct blade (OPNS, $X and A = 0$) | dual blade (IPNS, $X dot O = 0$) | stored by `Cga` |
| --- | --- | --- | --- |
| point | $X$ (1) | $X^*$ (4) | $X$ (1), tested by $Y dot X = 0$ |
| point pair | $P = X_1 and X_2$ (2) | $P^* = (X_1 and X_2)^*$ (3) | $P$ (2, direct) or $P^*$ (3, from `meet`) |
| circle | $X_1 and X_2 and X_3$ (3) | $z = S_1 and S_2$ (2) | $z$ (2, dual), tested by $X dot z = 0$ |
| sphere | $X_1 and X_2 and X_3 and X_4$ (4) | $S$ (1) | $S$ (1, dual), tested by $X dot S = 0$ |
| line | $X_1 and X_2 and e_oo$ (3) | $l = pi_1 and pi_2$ (2) | $l$ (2, dual), tested by $X dot l = 0$ |
| plane | $X_1 and X_2 and X_3 and e_oo$ (4) | $pi$ (1) | $pi$ (1, dual), tested by $X dot pi = 0$ |

The number in parentheses is the grade. For spheres, planes, circles and lines,
the lower-grade representative is the **dual (IPNS)** blade $O$, so incidence
is uniformly $Y dot O = 0$ (`Cga.incident y o`). One expression, one code path,
one contraction.

```ocaml
open Geom
let p = Cga.point3 in
let z = Cga.circle (p 1. 0. 0.) (p 0. 1. 0.) (p (-1.) 0. 0.) in
Nx.item [] (Cga.incident (p 0. (-1.) 0.) z)   (* true *)
Nx.item [] (Cga.incident (p 0. 0. 1.) z)      (* false *)
```

Three remarks. First, `Cga.point_pair x1 x2` stores the **direct (OPNS)**
grade-2 blade $P = X_1 and X_2$ (tested by $X and P = 0$), whereas meeting a
line and a sphere (`Cga.meet l s`) produces the grade-3 **dual (IPNS)** blade
$P^* = l and S$ (tested by `Cga.incident x (Cga.meet l s)` and dualised to $P$
before [[68e94c61|splitting the point pair]]; see
[[f862a6f6|A point pair is a hyperbolic 2-blade]]). Second, the star is an
involution only up to sign, $(A^*)^* = -A$ in `Cl(4,1)`, so `undual` is its own
function ([[d32870e7|The Hodge dual trades a blade for its complement]]). Third,
`Cga.meet` is the outer product of IPNS constraint blades
([[220225e1|Meet in CGA: spheres and planes intersect by wedging]]); use the
named constructors when building objects from points
([[5d4f04c6|Wedge the points, then dualise]]).
