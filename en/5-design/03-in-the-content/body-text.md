---
title: Body text
description: The width of the text, the heading scale and the links inside it.
section: 5 – The design
tags:
  - design
  - in-the-content
translationKey: gestaltung/im-inhalt/fliesstext
---

## The width of the text

**In this template** the page grid decides how wide the text gets — not a rule on the paragraph.
The [[en/7-reference/01-glossary#Frame|frame]] gives the content six of twelve columns, which is 672 px on a page capped at 1440 px — at
a font size of 1 rem, about 70 characters.

**Out of the box** Quartz does the same, only with different numbers: it caps the page through
`.page { max-width }`.

> [!note] What once stood here
> An earlier version additionally capped the body text at 68 characters. That is common advice, but
> it means two places answer the same question — the column width and the line length — and the
> second has to be pulled along on every change to the frame. The decision now lies in the grid
> alone.

## Where the rules come from

Headings, paragraphs, links, lists and quotes are styled by the theme “QuartzHub Basis”. It lies in
the project under `themes/QuartzHub Basis/`, has the format of an Obsidian theme and applies in the
[[en/7-reference/01-glossary#Vault|vault]] just the same. `content.scss` only holds what exists on the website alone.

## Headings

Six levels, but only four are larger than the text. Levels 5 and 6 switch to capitals and
letter-spacing, because a difference of one pixel is not information. There is more space **above**
the heading than below — the gap says what belongs to the heading.

## Links

Colour **and** underline. The underline is semi-transparent and set low, so that it does not cut
through the descenders; on [[en/7-reference/01-glossary#Hover|hover]] it becomes opaque. External links carry an arrow.

## Quotes

Bar in the accent colour, tinted surface, upright text. **Out of the box** the text is italic — over
several lines that reads worse, and a quote is a different voice, not a different tone.

## Highlight

`==marked==` takes `textHighlight` — a warm yellow in light mode, the accent with transparency in
dark mode. Both are measured against the text colour.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 4 variables are read by the section `body-content` in `content.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--codeFont` | `"Noto Sans Mono", ui-monospace, SFMono-Re…` | 5 other components |
| `--gray` | `#5F5F5F` · dark `#A1A1A1` | 21 other components |
| `--highlight` | `rgba(42, 78, 108, 0.10)` · dark `rgba(140, 184, 218, 0.12)` | only here |
| `--tpl-space-lg` | `1.5rem` | 11 other components |

These 52 variables are set by the theme “QuartzHub Basis”, in Obsidian's names. They too are under *Styles → Variables*; a new value goes into the theme and so applies in Obsidian as well.

| Variable | Value |
| --- | --- |
| `--blockquote-background-color` | `var(--background-modifier-hover)` = `rgba(42, 78, 108, 0.10)` |
| `--blockquote-border-color` | `var(--text-accent)` = `#1463A3` |
| `--blockquote-border-thickness` | `3px` |
| `--blockquote-color` | `var(--text-normal)` = `#333333` |
| `--blockquote-font-style` | `normal` |
| `--bold-color` | `var(--h1-color)` = `#17171A` |
| `--checklist-done-color` | `var(--text-muted)` = `#5F5F5F` |
| `--file-line-width` | `700px` |
| `--footnote-size` | `0.875em` |
| `--h1-letter-spacing` | `-0.011em` |
| `--h1-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h1-size` | `2.25em` |
| `--h1-weight` | `600` |
| `--h2-letter-spacing` | `-0.011em` |
| `--h2-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h2-size` | `1.75em` |
| `--h2-weight` | `600` |
| `--h3-letter-spacing` | `-0.011em` |
| `--h3-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h3-size` | `1.4em` |
| `--h3-weight` | `600` |
| `--h4-letter-spacing` | `-0.011em` |
| `--h4-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h4-size` | `1.15em` |
| `--h4-weight` | `600` |
| `--h5-letter-spacing` | `0.06em` |
| `--h5-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h5-size` | `1em` |
| `--h5-weight` | `700` |
| `--h6-letter-spacing` | `0.08em` |
| `--h6-line-height` | `var(--line-height-tight)` = `1.25` |
| `--h6-size` | `0.875em` |
| `--h6-weight` | `700` |
| `--heading-spacing` | `2.5rem` |
| `--hr-color` | `var(--background-modifier-border)` = `#DDDDDD` |
| `--hr-thickness` | `1px` |
| `--line-height-normal` | `1.6` |
| `--line-height-tight` | `1.25` |
| `--link-decoration` | `underline` |
| `--link-decoration-hover` | `underline` |
| `--link-decoration-thickness` | `1px` |
| `--link-external-decoration` | `underline` |
| `--link-external-decoration-hover` | `underline` |
| `--link-unresolved-color` | `var(--text-muted)` = `#5F5F5F` |
| `--link-unresolved-decoration-color` | `currentColor` |
| `--link-unresolved-decoration-style` | `dotted` |
| `--link-unresolved-opacity` | `0.5` |
| `--link-weight` | `600` |
| `--list-indent` | `var(--size-4-6)` |
| `--list-marker-color` | `var(--text-muted)` = `#5F5F5F` |
| `--list-spacing` | `var(--size-4-1)` |
| `--p-spacing` | `1.5rem` |

*These tables are generated: they are read out of the stylesheets and the theme rather than kept by hand.*
<!-- QuartzControl:variables:end -->
