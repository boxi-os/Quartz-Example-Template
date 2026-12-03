---
title: Callouts
description: Dreizehn Typen, alle neu gesetzt und gemessen.
section: 5 – Die Gestaltung
tags:
  - gestaltung
  - im-inhalt
  - callouts
translationKey: gestaltung/im-inhalt/callouts
---

## Von Haus aus

Quartz kennt dreizehn Typen und verteilt zehn Farbwerte darauf — drei Gruppen teilen sich je einen,
und `quote` liest die Akzentfarbe. Jeder Wert gilt in beiden Farbschemata gleich, dazu kommen ein
Rahmen und eine sehr blasse Fläche.

Gemessen gegen den hellen Grund dieser Vorlage scheitern **elf von dreizehn** an der WCAG-Schwelle:

| Typ | Standardfarbe | gegen hellen Grund |
| --- | --- | --- |
| `note` | `#448aff` | 3,23 : 1 |
| `question` | `#dba642` | 2,14 : 1 |
| `tip` | `#00bfa5` | 2,27 : 1 |
| `danger` / `failure` / `bug` | `#db4242` | 4,20 : 1 — und 4,16 : 1 im dunklen Modus |

## In dieser Vorlage

Alle dreizehn sind neu gesetzt, **je Modus einmal**, und zweifach gemessen: gegen den Seitengrund
und gegen die eigene getönte Fläche. Der knappste Wert ist 4,68 : 1 (`info` im hellen Modus). Der
Farbton bleibt erhalten — Blau bleibt Blau —, damit der Typ weiterhin an der Farbe erkennbar ist.

Dazu drei Struktur-Entscheidungen:

- **Balken statt Vollrahmen.** Ein Callout soll auffallen, ohne die Spalte zu zerschneiden.
- **Der Titel ist das Bedienelement**, wenn der Callout faltbar ist — mit eigenem Fokusring in der
  Typfarbe.
- **Verschachtelte Callouts** geben ihren Rahmen auf und behalten nur den Balken.

Farben, Balken und Fläche kommen aus dem Theme „QuartzHub Basis“, in Obsidians Namen:
`--callout-tip` gehört zu `tip`, `--callout-default` zu `note`, `--callout-summary` zu `abstract`,
`--callout-fail` zu `failure` und `--callout-error` zu `danger`. Mit demselben Theme im
[[7-nachschlagen/01-glossar#Vault|Vault]] sehen die Callouts in Obsidian genauso aus. Im [[7-nachschlagen/01-glossar#Stylesheet|Stylesheet]] `callouts.scss` steht nur
noch, was es allein auf der Website gibt: das Falten.

<!-- QuartzControl:variables:start -->
## Welche Variablen hier greifen

Diese 5 Variablen liest der Abschnitt `body-callouts` in `callouts.scss`. Ändern lassen sie sich in QuartzHub unter *Stile → Variablen* — ohne eine Zeile CSS.

| Variable | Wert | gilt außerdem für |
| --- | --- | --- |
| `--callout-color` | — | nur hier |
| `--icon-chevron` | im Stylesheet gesetzt (`foundation.scss`) | 6.4 – Variablen |
| `--tpl-focus-offset` | `2px` | 3 weitere Komponenten |
| `--tpl-focus-width` | `2px` | 3 weitere Komponenten |
| `--tpl-motion` | `150ms ease` | 13 weitere Komponenten |

Diese 21 Variablen setzt das Theme „QuartzHub Basis“, in Obsidians Namen. Auch sie stehen unter *Stile → Variablen*; ein neuer Wert kommt ins Theme und gilt damit auch in Obsidian.

| Variable | Wert |
| --- | --- |
| `--callout-blend-mode` | `normal` |
| `--callout-bug` | `#A21D62` · dunkel `#FF9BC8` |
| `--callout-content-padding` | `0 var(--size-4-4) var(--size-4-2)` |
| `--callout-default` | `#1D4ED8` · dunkel `#93B8FF` |
| `--callout-error` | `#B02020` · dunkel `#FF9C93` |
| `--callout-example` | `#6D28D9` · dunkel `#C3A6F7` |
| `--callout-fail` | `#B02020` · dunkel `#FF9C93` |
| `--callout-important` | `#0E7490` · dunkel `#5AC8DE` |
| `--callout-info` | `#0E7490` · dunkel `#5AC8DE` |
| `--callout-padding` | `var(--size-4-2) var(--size-4-4)` |
| `--callout-question` | `#8A5A00` · dunkel `#E8C25E` |
| `--callout-quote` | `var(--text-accent)` = `#1463A3` |
| `--callout-radius` | `var(--radius-m)` |
| `--callout-success` | `#136B34` · dunkel `#6DD68F` |
| `--callout-summary` | `#0369A1` · dunkel `#67C7EF` |
| `--callout-tip` | `#0F766E` · dunkel `#5AD3BC` |
| `--callout-title-padding` | `var(--size-4-2) var(--size-4-4)` |
| `--callout-title-weight` | `600` |
| `--callout-todo` | `#0E7490` · dunkel `#5AC8DE` |
| `--callout-warning` | `#9A4B06` · dunkel `#F0A868` |
| `--qh-callout-tint` | `8%` · dunkel `12%` |

*Diese Tabellen sind erzeugt: Sie werden aus den Stylesheets und dem Theme gelesen, nicht von Hand gepflegt.*
<!-- QuartzControl:variables:end -->
