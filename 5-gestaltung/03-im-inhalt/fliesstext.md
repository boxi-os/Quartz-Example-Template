---
title: Fließtext
description: Die Breite des Textes, die Überschriftenskala und die Links darin.
section: 5 – Die Gestaltung
tags:
  - gestaltung
  - im-inhalt
translationKey: gestaltung/im-inhalt/fliesstext
---

## Die Breite des Textes

**In dieser Vorlage** entscheidet das Seitenraster, wie breit der Text wird — nicht eine Regel am
Absatz. Der [[7-nachschlagen/01-glossar#Frame|Frame]] gibt dem Inhalt sechs von zwölf Spalten, das sind 672 px auf einer Seite, die bei
1440 px gedeckelt ist — bei 1 rem Schriftgröße rund 70 Zeichen.

**Von Haus aus** macht Quartz dasselbe, nur mit anderen Zahlen: Es begrenzt die Seite über
`.page { max-width }`.

> [!note] Was hier einmal stand
> Eine frühere Fassung begrenzte den Fließtext zusätzlich auf 68 Zeichen. Das ist ein verbreiteter
> Rat, führt aber dazu, dass zwei Stellen dieselbe Frage beantworten — die Spaltenbreite und die
> Zeilenlänge — und bei jeder Änderung am Frame nachgezogen werden muss. Die Entscheidung liegt
> jetzt nur noch im Raster.

## Woher die Regeln kommen

Überschriften, Absätze, Links, Listen und Zitate gestaltet das Theme „QuartzHub Basis“. Es liegt im
Projekt unter `themes/QuartzHub Basis/`, hat das Format eines Obsidian-Themes und gilt im [[7-nachschlagen/01-glossar#Vault|Vault]]
genauso. In `content.scss` steht nur noch, was es allein auf der Website gibt.

## Überschriften

Sechs Ebenen, aber nur vier sind größer als der Text. Ebene 5 und 6 wechseln zu Versalien und
Sperrung, weil ein Unterschied von einem Pixel keine Information ist. **Über** der Überschrift ist
mehr Abstand als darunter — die Lücke sagt, was zur Überschrift gehört.

## Links

Farbe **und** Unterstreichung. Die Unterstreichung ist halbtransparent und tief gesetzt, damit sie
die Unterlängen nicht zerschneidet; beim Überfahren wird sie deckend. Externe Links tragen einen
Pfeil.

## Zitate

Balken in der Akzentfarbe, getönte Fläche, aufrechter Text. **Von Haus aus** ist der Text kursiv —
über mehrere Zeilen liest sich das schlechter, und ein Zitat ist eine andere Stimme, kein anderer
Tonfall.

## Hervorhebung

`==markiert==` nimmt `textHighlight` — im hellen Modus ein warmes Gelb, im dunklen der Akzent mit
Transparenz. Beide sind gegen die Textfarbe gemessen.

<!-- QuartzControl:variables:start -->
## Welche Variablen hier greifen

Diese 4 Variablen liest der Abschnitt `body-content` in `content.scss`. Ändern lassen sie sich in QuartzHub unter *Stile → Variablen* — ohne eine Zeile CSS.

| Variable | Wert | gilt außerdem für |
| --- | --- | --- |
| `--codeFont` | `"Noto Sans Mono", ui-monospace, SFMono-Re…` | 5 weitere Komponenten |
| `--gray` | `#5F5F5F` · dunkel `#A1A1A1` | 21 weitere Komponenten |
| `--highlight` | `rgba(42, 78, 108, 0.10)` · dunkel `rgba(140, 184, 218, 0.12)` | nur hier |
| `--tpl-space-lg` | `1.5rem` | 11 weitere Komponenten |

Diese 52 Variablen setzt das Theme „QuartzHub Basis“, in Obsidians Namen. Auch sie stehen unter *Stile → Variablen*; ein neuer Wert kommt ins Theme und gilt damit auch in Obsidian.

| Variable | Wert |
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

*Diese Tabellen sind erzeugt: Sie werden aus den Stylesheets und dem Theme gelesen, nicht von Hand gepflegt.*
<!-- QuartzControl:variables:end -->
