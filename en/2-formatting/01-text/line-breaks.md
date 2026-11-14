---
title: Line breaks
description: Why a break in the source is not one on the page here — and how to force one.
section: 2 – Formatting
tags:
  - formatting
  - text
translationKey: formatierung/text/zeilenumbrueche
cover: "[[assets/covers/cover-text.svg]]"
---

## A break in the source is not one on the page

```md
First line
Second line
```

First line
Second line

Both lines form **one paragraph**. That is the behaviour of standard [[en/7-reference/01-glossary#Markdown|Markdown]]: a single break in
the source counts as a space, and the text flows.

That matters for notes that are written wrapped in the editor — like every page of this site. They
are wrapped at column 100 so that they can be read and compared; none of that is visible on the
page.

## Paragraph

```md
A paragraph.

A second paragraph, separated by a blank line.
```

A paragraph.

A second paragraph, separated by a blank line.

**That is the usual way.** Where a break is needed semantically, a paragraph is usually what is
meant.

## Forcing a break

For the cases where a break really does belong inside a paragraph — an address, a verse, a line in
a form:

```md
First line<br>Second line
```

First line<br>Second line

Or with two spaces at the end of the line, which is invisible in the source and therefore easily
lost.

## The switch behind it

Obsidian has a setting for this rule, strict line breaks, and since 5.1 Quartz takes it over as the
`strictLineBreaks` option of the *Obsidian flavored markdown*
[[en/7-reference/01-glossary#Plugin|plugin]]. With it off, the default in Obsidian and in Quartz
alike, **every** break in the source becomes a break on the page.

> [!warning] This template switches it on
> Measured without it, on Quartz 5.1: 3,081 forced breaks on 228 pages of this website, every one
> of them in the middle of a sentence. Anyone who wraps their notes in the editor — and almost
> everyone writing long texts does — gets chopped-up body text without the option.
>
> Anyone writing line by line (lists, verse, short lines) who really means the break switches it
> off again in QuartzHub under *Plugins → Installed*, on the plugin *Obsidian flavored markdown*.
