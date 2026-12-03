---
title: Callout colours
description: Thirteen types, all of them set anew and measured.
section: 5 – The design
tags:
  - design
  - in-the-content
  - callouts
translationKey: gestaltung/im-inhalt/callouts
---

## Out of the box

Quartz knows thirteen types and spreads ten colour values over them — three groups share one each,
and `quote` reads the accent colour. Each value holds in both colour schemes alike, plus a border
and a very pale surface.

Measured against the light ground of this template, **eleven of thirteen** fail the [[en/7-reference/01-glossary#WCAG|WCAG]]
threshold:

| Type | Default colour | against the light ground |
| --- | --- | --- |
| `note` | `#448aff` | 3.23 : 1 |
| `question` | `#dba642` | 2.14 : 1 |
| `tip` | `#00bfa5` | 2.27 : 1 |
| `danger` / `failure` / `bug` | `#db4242` | 4.20 : 1 — and 4.16 : 1 in dark mode |

## In this template

All thirteen are set anew, **once per mode**, and measured twice: against the page ground and
against their own tinted surface. The tightest value is 4.68 : 1 (`info` in light mode). The hue is
kept — blue stays blue — so that the type is still recognisable by its colour.

Plus three structural decisions:

- **A bar rather than a full [[en/7-reference/01-glossary#Frame|frame]].** A callout should stand out without cutting the column in two.
- **The title is the control** when the callout is foldable — with a focus ring of its own in the
  type colour.
- **Nested callouts** give up their frame and keep only the bar.

Colours, bar and surface come from the theme “QuartzHub Basis”, in Obsidian's names: `--callout-tip`
belongs to `tip`, `--callout-default` to `note`, `--callout-summary` to `abstract`,
`--callout-fail` to `failure` and `--callout-error` to `danger`. With the same theme in the
[[en/7-reference/01-glossary#Vault|vault]], callouts look the same in Obsidian. The [[en/7-reference/01-glossary#Stylesheet|stylesheet]] `callouts.scss` only holds what exists
on the website alone: the folding.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 5 variables are read by the section `body-callouts` in `callouts.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--callout-color` | — | only here |
| `--icon-chevron` | set in the stylesheet (`foundation.scss`) | 6.4 – Variables |
| `--tpl-focus-offset` | `2px` | 3 other components |
| `--tpl-focus-width` | `2px` | 3 other components |
| `--tpl-motion` | `150ms ease` | 13 other components |

These 21 variables are set by the theme “QuartzHub Basis”, in Obsidian's names. They too are under *Styles → Variables*; a new value goes into the theme and so applies in Obsidian as well.

| Variable | Value |
| --- | --- |
| `--callout-blend-mode` | `normal` |
| `--callout-bug` | `#A21D62` · dark `#FF9BC8` |
| `--callout-content-padding` | `0 var(--size-4-4) var(--size-4-2)` |
| `--callout-default` | `#1D4ED8` · dark `#93B8FF` |
| `--callout-error` | `#B02020` · dark `#FF9C93` |
| `--callout-example` | `#6D28D9` · dark `#C3A6F7` |
| `--callout-fail` | `#B02020` · dark `#FF9C93` |
| `--callout-important` | `#0E7490` · dark `#5AC8DE` |
| `--callout-info` | `#0E7490` · dark `#5AC8DE` |
| `--callout-padding` | `var(--size-4-2) var(--size-4-4)` |
| `--callout-question` | `#8A5A00` · dark `#E8C25E` |
| `--callout-quote` | `var(--text-accent)` = `#1463A3` |
| `--callout-radius` | `var(--radius-m)` |
| `--callout-success` | `#136B34` · dark `#6DD68F` |
| `--callout-summary` | `#0369A1` · dark `#67C7EF` |
| `--callout-tip` | `#0F766E` · dark `#5AD3BC` |
| `--callout-title-padding` | `var(--size-4-2) var(--size-4-4)` |
| `--callout-title-weight` | `600` |
| `--callout-todo` | `#0E7490` · dark `#5AC8DE` |
| `--callout-warning` | `#9A4B06` · dark `#F0A868` |
| `--qh-callout-tint` | `8%` · dark `12%` |

*These tables are generated: they are read out of the stylesheets and the theme rather than kept by hand.*
<!-- QuartzControl:variables:end -->
