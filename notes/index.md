+++
id = "index"
title = "Map of the geometric-algebra forest"
created = 2026-11-17T18:19:22Z
updated = 2026-11-19T10:08:48Z
tags = ["map"]
aliases = ["771f54e6", "forest map", "start here"]
+++

# Map of the geometric-algebra forest
These notes are a working map of geometric algebra as it is actually used in
robotics: the algebra first, then three models of space, then rigid motions,
then the software that makes it batch and differentiate. Every note is atomic;
the links are the argument.

A geometric algebra is a vector space you are allowed to multiply. One product
encodes the metric *and* the exterior structure, and every other operation —
dot product, cross product, quaternion rotation, homogeneous transform — turns
out to be a grade selection of it. That claim is unpacked in
[[0aef76c8|one product instead of a pile]] and made precise by
[[3122fc58|the Clifford relation]].

## The five trails

| trail | start here | what it gives you |
| --- | --- | --- |
| Foundations | [[3122fc58|The Clifford relation is the whole definition]] | blades, grades, products, duality, versors |
| Models | [[be8615ea|Three models, one core]] | `Cl(3,0,0)`, `Cl(3,0,1)`, `Cl(4,1)` and what lives in each |
| Motions | [[146686de|A motor is a dual quaternion]] | rigid motions as eight numbers, exp/log, ScLERP |
| Computing | [[095f0641|The last axis is the blade axis]] | shapes, structure constants, tracing, numerics |
| Pictures | [[b8a939ad|The geom-viz rendering model]] | turning algebra objects into SVG |

If you would rather be told in which order to read, take one of the
[[0eba01dd|four reading paths]]; if you want the flat list,
[[fa3785c9|the index of all notes]] lists every note by cluster. All nineteen
drawings are collected on [[68469ff7|the gallery page]].

## The five ideas worth carrying away

1. **A blade is a subspace with a magnitude and an orientation**
   ([[ad136f1c|A blade is a subspace with a magnitude]]). A bivector is a plane, not a normal vector.
2. **The sandwich is the only action** ([[dc7fd3f4|The sandwich is an algebra automorphism]]). Versors transform every
   object of the algebra the same way, and preserve every incidence relation
   for free.
3. **In the conformal model, distance is an inner product**
   ([[b24b87b3|Distance is an inner product]]): for conformal points $X$ and $Y$ representing
   Euclidean points $bold(x)$ and $bold(y)$,
   $X dot Y = -1 slash 2 norm(bold(x) - bold(y))^2$. Almost everything else in
   that model is a corollary.
4. **A rigid motion needs eight coefficients, not thirty-two** ([[146686de|A motor is a dual quaternion]]).
   The packed motor type is a dual quaternion wearing a different hat.
5. **Geometric predicates are polynomial** ([[5080aa18|Geometric predicates are polynomial]]), so they
   are good residuals for optimisation and good targets for autodiff.

## Provenance

The code samples and figures come from `murder/packages/geom`, the batched
OCaml geometric-algebra library (`Geom`, `Geom.E3`, `Geom.Pga`, `Geom.Cga`,
`Geom.Motor`) and its experimental renderer `geom-viz`. Where a note shows an
SVG, that SVG was drawn by `geom-viz` from the very objects the note is about.
The mathematics follows `geom/doc/notes.typ`; the module layout is
[[21d2f2bd|mapped here]], and convention clashes are flagged in
[[1d3a2467|the note on numerical cautions]].
