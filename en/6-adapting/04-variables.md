---
title: 6.4 – Variables
description: 61 variables of our own for everything around the note, Obsidian's variables for the note itself.
section: 6 – Adapting
tags:
  - adapting
translationKey: anpassen/variablen
---

**Neither this template's colours nor its measures live in the [[en/7-reference/01-glossary#Stylesheet|stylesheets]]; both come from
variables.** That is not cosmetics: after applying the template they stay editable in QuartzHub under *Styles →
Variables*, a value in [[en/7-reference/01-glossary#CSS and SCSS|SCSS]] does not.

There are two sets. **61 variables of our own** (`--tpl-…`) carry everything around the note: header,
columns, navigation, plugins. **The note itself** follows the theme “QuartzHub Basis”, and that speaks
Obsidian's names: `--h2-size`, `--p-spacing`, `--callout-tip`. That is why it looks the same in the
[[en/7-reference/01-glossary#Vault|vault]] when the same theme lies there.

## The six with the widest reach

| Token | Value | What changes |
| --- | --- | --- |
| `--tpl-space-md` | 1rem | basic gap around the note |
| `--tpl-target` | 44px | minimum size of **every** control |
| `--tpl-indent` | 0.85rem | one level in the [[en/7-reference/01-glossary#Explorer\|explorer]] *and* the table of contents |
| `--tpl-radius-md` | 8px | corners of cards, panels and buttons |
| `--tpl-accent-bar` | 3px | accent bar at the current entry and at marked code lines |
| `--tpl-motion` | 150ms | transition duration of controls |

## Two line heights, not one

`--tpl-leading-normal` is 1.6 and applies to text of normal size; in the note the theme says the same
with `--line-height-normal`. For everything set in
`--tpl-text-sm` or smaller there is `--tpl-leading-snug` at 1.4 rem.

That is not a nicety. 1.6 is a ratio for 1 rem across six grid columns. In a bar three columns wide it
puts lines of 14 px height too far apart — a
three-line paragraph then reads like three separate ones. That is exactly how the note box in the
sidebar looked. The three areas that consist of small type — left bar, right bar, footer — say it
once, instead of every component inside them repeating it.

## What the 61 are

All 61 are our own `--tpl-*` tokens — the actual system. Typefaces and the colours of the palette
do not stand here but under *Styles → Basics*; from those Quartz itself writes `--bodyFont`,
`--secondary` and the rest. Until 2026-09-20 font stacks and Quartz variables stood here too, and
the font stacks hid Quartz's own fallback ([[en/6-adapting/03-typefaces|6.3]]).

Three groups among them deserve a sentence each:

- **Two for the scrim** behind every drawer (`--tpl-backdrop`, `--tpl-backdrop-blur`): dimming and
  blur, the same value for the navigation and the explorer.
- **Six switches for the side columns**, see below.
- **Four surfaces** (`--tpl-col-left-bg`, `--tpl-col-right-bg`, `--tpl-header-bg`,
  `--tpl-footer-bg`): the side columns become strips from the header down to the footer, header
  and footer reach across the full width of the window. The default is the page ground, so they
  only show once you change them. QuartzHub does not check the contrast on them.

## What stands in the theme

Heading sizes, space between paragraphs, links, lists, quotes, tables, code and callouts. Under *Styles
→ Variables* the most important of them stand with the template's variables, all the others under “All
theme and build variables”. QuartzHub writes a new value into the theme.

**The callout colours** (`--callout-default` to `--callout-quote`, light and dark each) mean
**status**, not palette: a `warning` that follows the accent colour is no longer a `warning`. And they
are **measured, not chosen** — eleven of Quartz's thirteen callout types fail AA on a light ground. Every
title colour holds 4.5:1 on the ground *and* on the tinted surface of its own box. Whoever changes one
here can put it below that threshold, and QuartzHub says nothing about it.

## The side columns: staying put or scrolling along

Whether a side column stays put while the page scrolls is decided by **three variables per
column**, and they belong together: a column that stays put needs a height cap (otherwise it runs
out of the window and does not stay put at all) and a soft lower edge (otherwise the cap cuts a
line in half). Whoever switches a column switches all three; on the left, the position is enough
(see below).

| Variable | stays put | scrolls along |
| --- | --- | --- |
| `--tpl-col-…-position` | `sticky` | `static` |
| `--tpl-col-…-height` | `calc(100dvh - var(--tpl-header-h) - 2 * var(--tpl-space-lg))` | `none` |
| `--tpl-col-…-mask` | left `var(--tpl-fade-mask)`, right `var(--tpl-fade-mask-end)` | `none` |

`…` stands for `left` or `right`. **The default:** both stay put. The left column fades out softly
at top and bottom, the right one only at the bottom, because its headings stick to the top. A half
state is possible and looks like a bug — `static` with a height cap is a column that
stops in the middle of the text and scrolls inside itself.

**On the left, the position is enough.** When `--tpl-col-left-position` is `sticky` and height and
mask are still `none`, the template fills in the two values from the table itself. Anyone who enters
a height of their own keeps it. This holds in every current browser; an older one without this
ability still needs all three lines.

A column that scrolls inside itself hands the mouse wheel on to the page at its end. And one that
has nothing to scroll does not hold on to it in the first place — the page scrolls even with the
pointer over the navigation.

This handbook's navigation is about 340 px tall on the home page and at most about 770 px with a
chapter open. At a window height of 900 px it just fits; in a smaller window it scrolls inside
itself. The two columns switch at different widths: the left one from
901 px, the right one from 1201 px — below that they sit under the text, where staying put means
nothing.

## What does stand literally

Counted on 2026-12-03 across the 13 stylesheets, comments excluded: **16 colour values** in two
files. All for the same reason — a variable *cannot* stand in that
place.

| Where | What | Why |
| --- | --- | --- |
| `body-code` | 10 colours | The five syntax corrections — the replaced and the replacing value each. |
| `body-mermaid` | 4 colours | [[en/7-reference/01-glossary#Mermaid\|Mermaid]]'s error state and its two footnote colours, which it colours itself. |
| `a11y` | 2 greys | Inside `@media print`. On paper neither the light nor the dark palette applies. |
| everywhere | 22× `1px`/`2px` | Hairlines and focus rings. A line is one pixel wide, not one step of a grid. |
| everywhere | 29× `0.1em`, `1em` and others | Measures that relate to the type size rather than to the spacing scale — the size of an icon in line height. The three recurring letter-spacings became tokens on 2026-09-05. |
| 23 media queries | `480px`, `720px`, `900px`, `901px`, `1200px`, `1201px` | A media query cannot read a variable. |

## What repeats, and why it may

Two shapes stand in several sections of the stylesheets nearly word for word:

| Shape | in how many sections |
| --- | ---: |
| The panel heading — heading face, uppercase, semibold, muted, `--tpl-tracking-label` | 10 |
| The hovered link — accent colour, underlined, `--tpl-underline-offset` | 6 |

That could be pulled into one shared rule, and here that would be the wrong move. The sections of
the stylesheets are cut by component, and the documentation hangs off that: every page in this section carries the
table of the variables *its* component reads. Move the panel heading into the `base` section and it
disappears from those tables and turns up in one that nobody reads while adjusting the
[[en/7-reference/01-glossary#Backlinks|backlinks]].

What has to be shared are the **values** — and they are: `--tpl-tracking-label` and
`--tpl-underline-offset` stand once each and hold everywhere. The shape beside them is six lines,
readable where they take effect.

> [!note] A shared file would not be straightforward here anyway
> Sass solves this with partials (`_shared.scss`). QuartzHub does not allow a filename with a leading
> underscore, and a file without one would sit in the list under *Styles → Custom [[en/7-reference/01-glossary#CSS and SCSS|CSS]]* as a
> stylesheet that emits nothing.

## What Quartz does instead

**Out of the box** there are the nine colour variables and the typeface roles, but no scale for
spacing, radii, target sizes or motion. Values stand directly in the rules there. Anyone wanting to
change the base gap has to look for it in many places.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 44 variables are read by the section `base` in `foundation.scss`, `layout.scss` and `content.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--bodyFont` | `"Noto Sans", system-ui, "Segoe UI", Robot…` | 3 other components |
| `--col-right-ground` | set in the stylesheet (`layout.scss`) | only here |
| `--col-ring-reach` | set in the stylesheet (`layout.scss`) | only here |
| `--dark` | `#17171A` · dark `#FCFCFA` | 13 other components |
| `--darkgray` | `#333333` · dark `#DDDDDD` | 16 other components |
| `--icon-chevron` | set in the stylesheet (`foundation.scss`) | Callout colours |
| `--light` | `#FCFCFA` · dark `#16171A` | 11 other components |
| `--tpl-col-left-bg` | `var(--light)` = `#FCFCFA` | The explorer, The navigation |
| `--tpl-col-left-height` | `calc(100dvh - var(--tpl-header-h) - 2 * v…` | only here |
| `--tpl-col-left-mask` | `var(--tpl-fade-mask)` | only here |
| `--tpl-col-left-position` | `sticky` | only here |
| `--tpl-col-right-bg` | `var(--light)` = `#FCFCFA` | only here |
| `--tpl-col-right-height` | `calc(100dvh - var(--tpl-header-h) - 2 * v…` | only here |
| `--tpl-col-right-mask` | `var(--tpl-fade-mask-end)` | only here |
| `--tpl-col-right-position` | `sticky` | only here |
| `--tpl-fade` | `14px` | only here |
| `--tpl-fade-mask` | set in the stylesheet (`foundation.scss`) | only here |
| `--tpl-fade-mask-end` | set in the stylesheet (`foundation.scss`) | only here |
| `--tpl-focus-color` | `var(--secondary)` = `#1463A3` | plugin-forms |
| `--tpl-focus-offset` | `2px` | 3 other components |
| `--tpl-focus-width` | `2px` | 3 other components |
| `--tpl-footer-bg` | `var(--light)` = `#FCFCFA` | only here |
| `--tpl-footer-inline-pad` | `var(--tpl-space-lg)` = `1.5rem` | only here |
| `--tpl-header-h` | set in the stylesheet (`layout.scss`) | The explorer, The navigation |
| `--tpl-header-pad` | set in the stylesheet (`layout.scss`) | The header |
| `--tpl-icon-sm` | `0.95rem` | 3 other components |
| `--tpl-leading-normal` | `1.6` | The navigation, plugin-forms |
| `--tpl-leading-snug` | `1.4rem` | 5 other components |
| `--tpl-motion` | `150ms ease` | 13 other components |
| `--tpl-page-fade` | `24px` | The header |
| `--tpl-radius-md` | `8px` | 16 other components |
| `--tpl-radius-sm` | `4px` | 8 other components |
| `--tpl-rule` | `var(--lightgray)` = `#DDDDDD` | 18 other components |
| `--tpl-rule-control` | `color-mix(in srgb, var(--gray) 70%, var(-…` | 12 other components |
| `--tpl-rule-strong` | `var(--gray)` = `#5F5F5F` | 6 other components |
| `--tpl-rule-width` | `1px` | 23 other components |
| `--tpl-space-lg` | `1.5rem` | 11 other components |
| `--tpl-space-md` | `1rem` | 16 other components |
| `--tpl-space-sm` | `0.75rem` | 10 other components |
| `--tpl-space-xs` | `0.5rem` | 17 other components |
| `--tpl-surface-tint` | `var(--highlight)` = `rgba(42, 78, 108, 0.10)` | 13 other components |
| `--tpl-target` | `44px` | 13 other components |
| `--tpl-text-base` | `1rem` | 4 other components |
| `--tpl-text-xl` | `1.4rem` | The language switcher |

*This table is generated: it is read out of the stylesheets rather than kept by hand.*
<!-- QuartzControl:variables:end -->
