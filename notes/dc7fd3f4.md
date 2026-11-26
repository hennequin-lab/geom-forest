+++
id = "dc7fd3f4"
title = "The sandwich is an algebra automorphism"
created = 2026-11-17T18:19:22Z
updated = 2026-11-19T10:20:09Z
tags = ["ga/foundation"]
aliases = ["sandwich product", "conjugation action"]
+++

# The sandwich is an algebra automorphism
A versor $V$ acts on the algebra by

```typst
X |-> V X V^(-1),
```

the sandwich. Here $X$ is any multivector — a point, a sphere, a plane, a line
— and $V^(-1)$ is the inverse of the versor. Because it is conjugation by an
invertible element, it is an algebra automorphism: it preserves grades,
products, sums and therefore every incidence relation. It is also linear in
$X$, which means it has a matrix ([[db8d2e5e|The adjoint turns a sandwich into a matrix]]).

```ocaml
open Geom

let m = Motor.translate3 0. 0. 1. in
let s = Cga.sphere ~center:(Nx.create Nx.float32 [| 3 |] [| 0.; 0.; 0. |])
                   ~radius:(Nx.scalar Nx.float32 2.) in
let s' = Cga.apply_motor m s in
Nx.to_array (Cga.coords (Cga.sphere_center s'))   (* [|0.; 0.; 1.|] *)
```

![One sandwich moves every object: a point, a sphere, a circle, a line segment and a plane, all transformed by the same motor. Dashed shapes are before; solid shapes are after.](figures/sandwich-uniform.svg)

This is the single action in the library. `apply_rotor`, `apply_motor` and
`Algebra.sandwich` are the same operation with different knowledge of the
inverse: a rotor's inverse is its reverse, a motor's is its reverse too (the
Clifford conjugate agrees, because a motor is even), and a general versor's is
$tilde(V) / lr(chevron.l tilde(V) V chevron.r)_0$. Even grade-1 vectors are
versors: sandwiching an object by a plane vector reflects it across that plane,
and sandwiching it by a sphere vector inverts it in that sphere
([[669450cb|Reflections and spherical inversions are grade-1 sandwiches]]).

Because the action is uniform, there is no per-object transform function in the
library, and no risk of transforming a sphere correctly and its centre
incorrectly. That uniformity is the practical payoff of
[[0aef76c8|the whole enterprise]], and it is what
[[7c7870c2|the renderer]] exploits when it draws any object at all.
