# SnowCamp 2027

SliDesk theme for talks at [SnowCamp 2027](https://snowcamp.io/) (Grenoble, 14–16 January 2027).

## Install

```sh
slidesk theme install @lgatellier/snowcamp
```

The theme is installed in `themes/@lgatellier__snowcamp/` and its CSS is loaded automatically.

## Cover slide

Add the `cover` class to your first slide to get the SnowCamp banner:

```
## My talk title .[cover]
```

## Sponsors slide

A "Merci aux sponsors" slide with the 2027 sponsors (Étoile, Flocon) and partners:

```
!include(themes/@lgatellier__snowcamp/sponsors.sdf)
```

## Layout classes

- `.[title-top]`: title at the top of the slide
- `.[text-left]`: left-aligned text and headings
- `.[split]`: two columns, using `<div class="content"><div>…</div><div>…</div></div>`
- `.speaker`: speaker block with a round photo (see `speakers.sdf` and `speaker-single.sdf`)
