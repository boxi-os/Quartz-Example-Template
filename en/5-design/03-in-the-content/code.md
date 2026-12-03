---
title: Code styling
description: Inline, blocks, the language label and the copy button.
section: 5 – The design
tags:
  - design
  - in-the-content
  - code
translationKey: gestaltung/im-inhalt/code
---

## Inline

**Out of the box** a box with a border. **In this template** a tint without a border — enough to
separate, too little to interrupt. Set slightly smaller (0.9em), because the mono next to
the text face otherwise looks too big.

## Blocks

The surface comes from the template, not from the syntax theme: `keepBackground: false` makes shiki
set only the character colours. Only that way does the block fit in both colour schemes.

It is **lighter than the rest of the tint** and has a [[en/7-reference/01-glossary#Token|token]] of its own in the theme
“QuartzHub Basis” (`--code-background`, `#F0F0EE` in light mode, `lightgray` in dark). A block is a large
area, and the tint that is right for one word of inline code turns twenty lines into a grey slab.
Measured, what it buys:

| Colour | on `lightgray` | on the lighter surface |
| --- | --- | --- |
| Text (`#24292E`) | 10.80 : 1 | 12.85 : 1 |
| Blue (`#005CC5`) | 4.63 : 1 | 5.51 : 1 |
| Purple (`#6F42C1`) | 4.79 : 1 | 5.71 : 1 |
| Orange (`#E36209`) | 2.57 : 1 | 3.06 : 1 |

It is paid for in separation: the surface only stands at 1.11 : 1 against the page ground instead of
1.32 : 1. That is why the block gets a border in `lightgray`, the colour that would otherwise be its
fill.

## Five colours of the syntax theme are corrected

The lighter ground was not enough. So the count was made over the **whole built site**: every
`--shiki-light` and `--shiki-dark` value on all 333 pages, with its frequency and its [[en/7-reference/01-glossary#Contrast|contrast]]
against the code surface. Five pairs failed:

| Colour | what for | before | now |
| --- | --- | --- | --- |
| `#22863A` light | strings, tags (206×) | 4.05 : 1 | `#1F7A35` — 4.73 : 1 |
| `#D73A49` light | keywords (112×) | 4.01 : 1 | `#CA2938` — 4.74 : 1 |
| `#E36209` light | constants, [[en/7-reference/01-glossary#CSS and SCSS\|CSS]] variables (82×) | 3.06 : 1 | `#B04C07` — 4.74 : 1 |
| `#6A737D` light | comments (4×) | 4.22 : 1 | `#636B74` — 4.74 : 1 |
| `#6A737D` dark | comments (4×) | 2.82 : 1 | `#949CA4` — 4.88 : 1 |

Every correction keeps the hue and the saturation and changes only the lightness — `github-light`
still reads as `github-light`. It is the same thing this template does with Quartz's [[en/7-reference/01-glossary#Callout|callout]]
colours.

> [!note] How that works technically
> shiki writes the colour **inline onto every single `<span>`**
> (`style="--shiki-light:#E36209;--shiki-dark:#FFAB70;"`). With the theme, its code colours apply, in
> Obsidian's names: `--code-keyword` for keywords, `--code-string` for strings and so on. The
> corrected values stand there. The same five corrections also stand in `content.scss`, for a site
> without a theme; there they override the *variable* with `!important`, because an inline
> declaration wins otherwise.

Long lines do not wrap, they scroll inside the block.

## The language label

At the top left stands the language — as a `::before` in the [[en/7-reference/01-glossary#Stylesheet|stylesheet]], not as an element. So it
does not end up in a copy, nor in the reading order.

## The copy button

**Out of the box** it appears only on [[en/7-reference/01-glossary#Hover|hover]] with a pointer — on a smartphone it is therefore
unreachable.

**In this template** it appears on hover, **on focus** and **permanently on devices without a
pointer** (`@media (hover: none)`). It measures 44 px, while the symbol inside stays small. It is
hidden through `opacity`, never through `display` — otherwise it would not be there for the
keyboard at all.

And it is **the icon alone**: no border, no surface. Its state is the colour of the icon, from
`gray` to `dark`.

> [!bug] The exception to the layering rule
> "Everything in `custom.scss` is unlayered and therefore beats the [[en/7-reference/01-glossary#Plugin|plugin]] styles" — true for
> component CSS, not for **resource stylesheets**. Quartz ships this button's styling in
> `static/resource-style-….css`, unlayered and linked *after* `index.css`. At equal specificity the
> later rule wins:
>
> ```css
> .clipboard-button { float: right; border: 1px solid; border-color: var(--dark);
>                     background-color: var(--light); margin: .3rem; padding: .4rem }
> ```
>
> Measured on the built page: the button still reported a 1px border and `--light` behind it,
> although every rule in this template said `border: none` and `background: transparent`. One
> descendant in the selector (`pre .clipboard-button`) settles it.

## Highlighted lines

Surface **and** a bar on the left. A tint alone is too weak on a block that is tinted anyway.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 18 variables are read by the section `body-code` in `content.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--codeFont` | `"Noto Sans Mono", ui-monospace, SFMono-Re…` | 5 other components |
| `--dark` | `#17171A` · dark `#FCFCFA` | 13 other components |
| `--gray` | `#5F5F5F` · dark `#A1A1A1` | 21 other components |
| `--headerFont` | `"Noto Sans", system-ui, "Segoe UI", Robot…` | 12 other components |
| `--secondary` | `#1463A3` · dark `#699DC3` | 19 other components |
| `--tpl-accent-bar` | `3px` | 5 other components |
| `--tpl-motion` | `150ms ease` | 13 other components |
| `--tpl-radius-md` | `8px` | 16 other components |
| `--tpl-rule` | `var(--lightgray)` = `#DDDDDD` | 18 other components |
| `--tpl-rule-width` | `1px` | 23 other components |
| `--tpl-space-2xs` | `0.25rem` | 14 other components |
| `--tpl-space-lg` | `1.5rem` | 11 other components |
| `--tpl-space-md` | `1rem` | 16 other components |
| `--tpl-surface` | `var(--lightgray)` = `#DDDDDD` | 7 other components |
| `--tpl-surface-tint` | `var(--highlight)` = `rgba(42, 78, 108, 0.10)` | 13 other components |
| `--tpl-target` | `44px` | 13 other components |
| `--tpl-text-xs` | `0.78rem` | 10 other components |
| `--tpl-tracking-caps` | `0.06em` | 3.1 – Bases |

These 14 variables are set by the theme “QuartzHub Basis”, in Obsidian's names. They too are under *Styles → Variables*; a new value goes into the theme and so applies in Obsidian as well.

| Variable | Value |
| --- | --- |
| `--code-background` | `color-mix(in srgb, var(--background-modif…` · dark `var(--background-modifier-border)` |
| `--code-comment` | `#636B74` · dark `#949CA4` |
| `--code-function` | `#6F42C1` · dark `#B392F0` |
| `--code-important` | `#B04C07` · dark `#FFAB70` |
| `--code-keyword` | `#CA2938` · dark `#F97583` |
| `--code-operator` | `#CA2938` · dark `#F97583` |
| `--code-property` | `#005CC5` · dark `#79B8FF` |
| `--code-punctuation` | `var(--text-normal)` = `#333333` |
| `--code-radius` | `var(--radius-s)` |
| `--code-size` | `0.9em` |
| `--code-string` | `#032F62` · dark `#9ECBFF` |
| `--code-tag` | `#1F7A35` · dark `#85E89D` |
| `--code-value` | `#005CC5` · dark `#79B8FF` |
| `--code-white-space` | `pre` |

*These tables are generated: they are read out of the stylesheets and the theme rather than kept by hand.*
<!-- QuartzControl:variables:end -->
