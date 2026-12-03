---
title: Title and date
description: The heading of the page and the line below it.
section: 5 – The design
tags:
  - design
  - above-the-content
translationKey: gestaltung/ueber-dem-inhalt/titel-und-datum
---

## The title

**Out of the box** Quartz sets the page heading at the same size as an `h1` in the text.

**In this template** it is larger and more tightly tracked (`letter-spacing: -0.02em`), and its
lines are balanced rather than filled (`text-wrap: balance`): a title is skimmed, not read line by
line, and one that wraps after four words looks like an oversight.

On narrow screens it drops one step — at 390 px the full size would be half the screen. All of this
stands in the theme “QuartzHub Basis” and in Obsidian applies to the title above the note as well. A
value of your own for `--inline-title-size` replaces both steps, the smaller one too.

## Date and reading time

**Out of the box** a line in the text colour.

**In this template** muted, smaller, and the parts are separated by a middle dot that is paler
still than the text. The values are the content; the punctuation steps back.

## Where the date comes from

From the [[en/7-reference/01-glossary#Frontmatter|frontmatter]], otherwise from the file system — in that order, set on the *Created modified
date* [[en/7-reference/01-glossary#Plugin|plugin]].

> [!warning] A symlink takes Quartz's git dates away
> Out of the box the order is `frontmatter → git → filesystem`, and [[en/7-reference/01-glossary#git|git]] would be the better source:
> a [[en/7-reference/01-glossary#Commit|commit]] date survives a copy, a restore and a fresh checkout, a file's modification time does
> not. It is missing here all the same. This site's content lives in an Obsidian [[en/7-reference/01-glossary#Vault|vault]] that
> `content/` points to as a [[en/7-reference/01-glossary#Symlink|symlink]]; the plugin follows the symlink and does find the vault's git,
> but then computes the file's path against the project directory — and so asks for a path that
> leads back out of the vault. Every lookup fails. That is why **250 of the 254 pages** produced
> *"isn't yet tracked by git, dates will be inaccurate"* in the [[en/7-reference/01-glossary#Build|build]] log; the only silent ones were
> the four pages carrying a `lastmod` in their frontmatter, which never ask git in the first place.
> The date came from the file system the whole time, so `git` in the list was nothing but noise. The
> bug is reported; once it is fixed, `git` belongs back in front.

> [!note] The format follows the page, not the site
> Quartz formats dates site-wide by `configuration.locale`, which is German here. The multilingual
> plugin's `localizeDates` re-formats every `<time>` element in the browser in the language of the
> page, so an English page shows an English date.

<!-- QuartzControl:variables:start -->
## Which variables apply here

These 5 variables are read by the beginning of `content.scss`. They can be changed in QuartzHub under *Styles → Variables* — without a line of CSS.

| Variable | Value | also applies to |
| --- | --- | --- |
| `--gray` | `#5F5F5F` · dark `#A1A1A1` | 21 other components |
| `--tpl-rule-strong` | `var(--gray)` = `#5F5F5F` | 6 other components |
| `--tpl-space-2xs` | `0.25rem` | 14 other components |
| `--tpl-space-xs` | `0.5rem` | 17 other components |
| `--tpl-text-sm` | `0.875rem` | 18 other components |

These 4 variables are set by the theme “QuartzHub Basis”, in Obsidian's names. They too are under *Styles → Variables*; a new value goes into the theme and so applies in Obsidian as well.

| Variable | Value |
| --- | --- |
| `--inline-title-line-height` | `var(--line-height-tight)` = `1.25` |
| `--inline-title-margin-bottom` | `var(--size-4-2)` |
| `--inline-title-size` | `2.25em` |
| `--inline-title-weight` | `700` |

*These tables are generated: they are read out of the stylesheets and the theme rather than kept by hand.*
<!-- QuartzControl:variables:end -->
