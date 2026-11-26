# Geometric algebra for robotics — a forest

An [EG](https://github.com/hennequin-lab/eg) vault of 83 densely inter-linked
atomic notes and 19 vector figures on geometric algebra for robotics, written
around the [`geom`](https://github.com/hennequin-lab/murder/tree/main/packages/geom)
library in the [`murder`](https://github.com/hennequin-lab/murder) monorepo and
its renderer `geom.viz`. Every code sample is a snippet of that library, and
every figure is drawn by `geom.viz` from the very objects the note is about.

Published at <https://hennequin-lab.github.io/geom-forest/>.

## Usage

Preview the vault with live rebuilds:

```sh
eg serve --vault .
```

or validate and build the static site:

```sh
eg check --vault .
eg build --vault .
```

Start at **Map of the geometric-algebra forest** (`index`), follow one of the
**Four reading paths through the forest** (`0eba01dd`), or browse all nineteen
drawings in **Gallery of figures** (`68469ff7`).

## Regenerating the figures (`src/`)

`src/` is a standalone OCaml project using Dune package management (`dune.lock`,
pinning `murder`'s `geom` and `cmdargs` and inheriting `raven`'s `nx`, `rune`,
and `hugin`). To regenerate `figures/*.svg` and run the numerical checks quoted
in the notes:

```sh
cd src && dune exec ./generate_figures.exe -- -d ../figures
eg build --full --vault .
```

Every figure is generated as a vector SVG with transparent paper and
`currentColor` ink; `eg build` inlines local `.svg` figures directly into the
note pages so they adapt live to both the dark and light themes.

## Publishing

<https://hennequin-lab.github.io/geom-forest/> is a GitHub Pages project site
served under `/geom-forest/`. `.eg/config.toml` sets `base_url = "/geom-forest/"`,
which `eg build` uses for all internal URLs, and on every push to `main`
`.github/workflows/pages.yml` deploys the committed `site/` directory.

## Shape of the forest

Hub notes (**Map of the geometric-algebra forest**, **Four reading paths through
the forest**, **Gallery of figures**, **Index of all notes**) and five clusters:

| cluster | tag | trailhead |
| --- | --- | --- |
| the algebra itself | `ga/foundation` | `The Clifford relation is the whole definition` (`3122fc58`) |
| three models of space | `ga/model` | `Three models, one core` (`be8615ea`) |
| rigid motions | `ga/motion` | `A motor is a dual quaternion` (`146686de`) |
| software and numerics | `ga/computing` | `The last axis is the blade axis` (`095f0641`) |
| pictures | `ga/viz` | `The geom-viz rendering model` (`b8a939ad`) |

83 notes, over 550 wikilinks, 0 broken links and 0 orphans.
