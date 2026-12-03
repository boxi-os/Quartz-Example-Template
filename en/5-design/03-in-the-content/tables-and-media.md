---
title: Tables and media
description: Two elements that want to blow up the column.
section: 5 – The design
tags:
  - design
  - in-the-content
translationKey: gestaltung/im-inhalt/tabellen-und-medien
---

## Tables

**Out of the box** Quartz [[en/7-reference/01-glossary#Frame|frames]] the table and sets the padding directly on the element.

**In this template** there are no vertical lines and no outer frame: a hairline under each row,
and the last row loses its line. The header is set semibold in the heading typeface and does not
wrap. These rules, and those for images, embeds and embedded notes below, stand in the theme
“QuartzHub Basis” and apply in Obsidian too.

The scrolling sits on the container Quartz puts around every table — **not on the table itself.**
The obvious first attempt (`display: block; overflow-x: auto` on the `<table>`) takes the table
layout apart: while building, it made the keys and values of the property table slide on top of
each other.

## Images

A delicate border and rounded corners. Without a border an image with a white background looks like
a hole on the warm ground of this page.

An explicitly set width (`![[image.png|300]]`) is kept; the template only caps it.

## Embeds

An `iframe` gets `aspect-ratio: 16/9`. Without that rule it collapses to zero height in a grid cell
— which happens exactly when the page uses a grid of its own, that is, everywhere in this template.

## Transcluded notes

A dashed bar and a tinted surface: you should see where foreign content begins and ends. **Out of
the box** an embed is not visually separated from the surrounding text.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 2 variables are read by the section `body-media` in `content.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--tpl-radius-md` | `8px` | 16 other components |
| `--tpl-surface` | `var(--lightgray)` = `#DDDDDD` | 7 other components |

These 11 variables are set by the theme “QuartzHub Basis”, in Obsidian's names. They too are under *Styles → Variables*; a new value goes into the theme and so applies in Obsidian as well.

| Variable | Value |
| --- | --- |
| `--embed-background` | `var(--background-modifier-hover)` = `rgba(42, 78, 108, 0.10)` |
| `--embed-border-start` | `2px dashed var(--text-faint)` |
| `--table-border-color` | `var(--background-modifier-border)` = `#DDDDDD` |
| `--table-cell-vertical-alignment` | `top` |
| `--table-header-color` | `var(--h2-color)` = `#17171A` |
| `--table-header-font` | `var(--h2-font, inherit)` |
| `--table-header-size` | `1em` |
| `--table-header-weight` | `600` |
| `--table-line-height` | `var(--line-height-normal)` = `1.6` |
| `--table-text-size` | `1em` |
| `--table-white-space` | `normal` |

*These tables are generated: they are read out of the stylesheets and the theme rather than kept by hand.*
<!-- QuartzControl:variables:end -->
