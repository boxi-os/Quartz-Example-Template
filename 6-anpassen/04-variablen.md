---
title: 6.4 – Variablen
description: 61 eigene Variablen für alles um die Notiz herum, Obsidians Variablen für die Notiz selbst.
section: 6 – Anpassen
tags:
  - anpassen
translationKey: anpassen/variablen
---

**Farbe und Maß dieser Vorlage stehen nicht in den [[7-nachschlagen/01-glossar#Stylesheet|Stylesheets]], sondern in Variablen.** Das ist
keine Kosmetik: Nach dem Import bleiben sie in QuartzHub unter *Stile → Variablen* bearbeitbar, ein
Wert in [[7-nachschlagen/01-glossar#CSS und SCSS|SCSS]] nicht.

Es sind zwei Sätze. **61 eigene Variablen** (`--tpl-…`) tragen alles um die Notiz herum: Kopf, Spalten,
Navigation, Plugins. **Die Notiz selbst** folgt dem Theme „QuartzHub Basis“, und das spricht Obsidians
Namen: `--h2-size`, `--p-spacing`, `--callout-tip`. Deshalb sieht sie im [[7-nachschlagen/01-glossar#Vault|Vault]] genauso aus, wenn dort
dasselbe Theme liegt.

## Die sechs mit der größten Reichweite

| Token | Wert | Was sich ändert |
| --- | --- | --- |
| `--tpl-space-md` | 1rem | Grundabstand um die Notiz herum |
| `--tpl-target` | 44px | Mindestgröße **aller** Bedienelemente |
| `--tpl-indent` | 0.85rem | Eine Ebene in [[7-nachschlagen/01-glossar#Explorer\|Explorer]] *und* Inhaltsverzeichnis |
| `--tpl-radius-md` | 8px | Ecken von Karten, Panels und Buttons |
| `--tpl-accent-bar` | 3px | Akzentbalken am aktuellen Eintrag und an markierten Code-Zeilen |
| `--tpl-motion` | 150ms | Übergangsdauer von Bedienelementen |

## Zwei Zeilenabstände, nicht einer

`--tpl-leading-normal` steht auf 1,6 und gilt für Text in normaler Größe; in der Notiz sagt
das Theme dasselbe mit `--line-height-normal`. Für alles, was in
`--tpl-text-sm` oder kleiner gesetzt ist, gibt es `--tpl-leading-snug` mit 1,4 rem.

Das ist keine Feinheit. 1,6 ist ein Verhältnis für 1 rem über sechs Rasterspalten. In einer drei
Spalten schmalen Leiste stehen Zeilen von 14 px Höhe damit zu weit auseinander — ein dreizeiliger
Absatz liest sich dann wie drei einzelne. Genau so sah die Notiz-Box in der Seitenleiste aus. Die drei Bereiche, die aus Kleinschrift bestehen — linke
Leiste, rechte Leiste, Fußzeile — sagen das einmal, statt dass jede Komponente darin es wiederholt.

## Woraus die 61 bestehen

Alle 61 sind eigene `--tpl-*`-Tokens — das eigentliche System. Schriften und die Farben der Palette
stehen nicht hier, sondern unter *Stile → Basis*; aus ihnen schreibt Quartz selbst `--bodyFont`,
`--secondary` und die übrigen. Bis zum 20.09.2026 standen hier auch Schriftstapel und Quartz-
Variablen, und die Schriftstapel verdeckten dabei Quartz' eigenen Rückfall
([[6-anpassen/03-schriften|6.3]]).

Drei Gruppen darunter verdienen je einen Satz:

- **Zwei für den Schleier** hinter jeder Schublade (`--tpl-backdrop`, `--tpl-backdrop-blur`):
  Abdunklung und Unschärfe, für die Navigation und den Explorer derselbe Wert.
- **Sechs Schalter für die Seitenspalten**, siehe unten.
- **Vier Flächen** (`--tpl-col-left-bg`, `--tpl-col-right-bg`, `--tpl-header-bg`,
  `--tpl-footer-bg`): Die Seitenspalten werden zu Streifen vom Kopf bis zum Fuß, Kopf und Fuß
  reichen über die ganze Fensterbreite. Vorgabe ist der Seitengrund, also sieht man sie erst, wenn
  man sie ändert. QuartzHub prüft den Kontrast darauf nicht.

## Was im Theme steht

Schriftgrößen der Überschriften, Abstände zwischen Absätzen, Links, Listen, Zitate, Tabellen, Code und
Callouts. Unter *Stile → Variablen* stehen die wichtigsten davon bei den Variablen der Vorlage, alle
übrigen unter „Alle Theme- und Build-Variablen“. Einen neuen Wert schreibt QuartzHub ins Theme.

**Die Callout-Farben** (`--callout-default` bis `--callout-quote`, je hell und dunkel) bedeuten
**Status**, nicht Palette: Ein `warning`, das der Akzentfarbe folgt, ist kein `warning` mehr. Und sie
sind **gemessen, nicht gewählt** — elf von Quartz' dreizehn Callout-Typen fallen auf hellem Grund durch AA.
Jede Titelfarbe hält 4,5:1 auf dem Grund *und* auf der getönten Fläche ihres eigenen Kastens. Wer hier
eine ändert, kann sie unter diese Schwelle setzen, und QuartzHub sagt nichts dazu.

## Die Seitenspalten: stehen bleiben oder mitlaufen

Ob eine Seitenspalte beim Rollen stehen bleibt, entscheiden **drei Variablen je Spalte**, und sie
gehören zusammen: Eine Spalte, die stehen bleibt, braucht einen Höhendeckel (sonst ragt sie aus dem
Fenster und bleibt gar nicht stehen) und eine weiche Unterkante (sonst schneidet der Deckel eine
Zeile mitten durch). Wer eine Spalte umstellt, stellt alle drei um; links genügt die Position
(siehe unten).

| Variable | stehen bleiben | mitlaufen |
| --- | --- | --- |
| `--tpl-col-…-position` | `sticky` | `static` |
| `--tpl-col-…-height` | `calc(100dvh - var(--tpl-header-h) - 2 * var(--tpl-space-lg))` | `none` |
| `--tpl-col-…-mask` | links `var(--tpl-fade-mask)`, rechts `var(--tpl-fade-mask-end)` | `none` |

Für `…` steht `left` oder `right`. **Die Vorgabe:** Beide bleiben stehen. Links blendet die
Spalte oben und unten weich aus, rechts nur unten, weil dort die Überschriften oben kleben. Ein
halber Zustand ist möglich und sieht aus wie ein Fehler — `static` mit Höhendeckel ist eine Spalte,
die mitten im Text aufhört und in sich selbst rollt.

**Links genügt die Position.** Steht `--tpl-col-left-position` auf `sticky` und stehen Höhe und
Maske noch auf `none`, setzt die Vorlage die zwei Werte aus der Tabelle selbst ein. Wer eine eigene
Höhe einträgt, behält sie. Das gilt in allen aktuellen Browsern; ein älterer ohne diese Fähigkeit
braucht weiter alle drei Zeilen.

Eine Spalte, die in sich selbst rollt, gibt das Mausrad an ihrem Ende an die Seite weiter. Und eine,
die nichts zu rollen hat, hält es gar nicht erst fest — die Seite rollt, auch wenn der Mauszeiger
über der Navigation steht.

Die Navigation dieses Handbuchs ist auf der Startseite rund 340 px hoch und mit offenem Kapitel
höchstens rund 770 px. Bei 900 px Fensterhöhe passt sie gerade noch hinein, in einem kleineren
Fenster rollt sie in sich selbst. Die zwei Spalten schalten an verschiedenen Breiten um: links ab
901 px, rechts ab 1201 px — darunter liegen sie unter dem Text, wo Stehenbleiben nichts bedeutet.

## Was doch literal dasteht

Gezählt am 03.12.2026 über die 13 Stylesheets, Kommentare abgezogen: **16 Farbwerte** in zwei
Dateien. Alle haben denselben Grund — an dieser Stelle *kann* keine
Variable stehen.

| Wo | Was | Warum |
| --- | --- | --- |
| `body-code` | 10 Farben | Die fünf Syntax-Korrekturen — je der ersetzte und der ersetzende Wert. |
| `body-mermaid` | 4 Farben | Mermaids Fehlerzustand und seine zwei Fußnotenfarben, die es selbst einfärbt. |
| `a11y` | 2 Grautöne | In `@media print`. Auf Papier gilt weder die helle noch die dunkle Palette. |
| überall | 22× `1px`/`2px` | Haarlinien und Fokusringe. Eine Linie ist ein Pixel breit, nicht ein Rasterschritt. |
| überall | 29× `0.1em`, `1em` u. a. | Maße, die sich auf die Schriftgröße beziehen und nicht auf die Abstandsskala — die Größe eines Symbols in Zeilenhöhe. Die drei wiederkehrenden Laufweiten sind seit dem 05.09.2026 Tokens. |
| 23 Media-Queries | `480px`, `720px`, `900px`, `901px`, `1200px`, `1201px` | Eine Media-Query kann keine Variable lesen. |

## Was sich wiederholt, und warum es das darf

Zwei Formen stehen in mehreren Abschnitten der Stylesheets fast wortgleich:

| Form | in wie vielen Abschnitten |
| --- | ---: |
| Die Panel-Überschrift — Überschriftenschrift, versal, halbfett, gedämpft, `--tpl-tracking-label` | 10 |
| Der überfahrene Link — Akzentfarbe, unterstrichen, `--tpl-underline-offset` | 6 |

Das ließe sich zu einer gemeinsamen Regel zusammenziehen, und genau das wäre hier falsch. Die
Abschnitte der Stylesheets sind nach Komponenten geschnitten, und die Doku hängt daran: Auf jeder Seite dieses
Bereichs steht die Tabelle der Variablen, die *ihre* Komponente liest. Zöge man die Panel-Überschrift
in den Abschnitt `base`, verschwände sie aus diesen Tabellen und tauchte in einer auf, die niemand
liest, während man die [[7-nachschlagen/01-glossar#Rückverweise|Rückverweise]] anpasst.

Was geteilt werden muss, sind die **Werte** — und die sind es: `--tpl-tracking-label` und
`--tpl-underline-offset` stehen je einmal und gelten überall. Die Form daneben ist sechs Zeilen, die
lesbar dort stehen, wo sie wirken.

> [!note] Eine gemeinsame Datei ginge hier ohnehin nicht ohne Weiteres
> Sass löst so etwas über Partials (`_shared.scss`). QuartzHub lässt einen Dateinamen mit führendem
> Unterstrich nicht zu, und eine Datei ohne ihn stünde in der Liste unter *Stile → Eigenes [[7-nachschlagen/01-glossar#CSS und SCSS|CSS]]* als
> Stylesheet, das nichts ausgibt.

## Was Quartz stattdessen tut

**Von Haus aus** gibt es die neun Farbvariablen und die Schriftrollen, aber keine Skala für
Abstände, Radien, Zielgrößen oder Bewegung. Werte stehen dort direkt in den Regeln. Wer den
Grundabstand ändern will, sucht ihn an vielen Stellen.

<!-- QuartzControl:variables:start -->
## Welche Variablen hier greifen

Diese 44 Variablen liest der Abschnitt `base` in `foundation.scss`, `layout.scss` und `content.scss`. Ändern lassen sie sich in QuartzHub unter *Stile → Variablen* — ohne eine Zeile CSS.

| Variable | Wert | gilt außerdem für |
| --- | --- | --- |
| `--bodyFont` | `"Noto Sans", system-ui, "Segoe UI", Robot…` | 3 weitere Komponenten |
| `--col-right-ground` | im Stylesheet gesetzt (`layout.scss`) | nur hier |
| `--col-ring-reach` | im Stylesheet gesetzt (`layout.scss`) | nur hier |
| `--dark` | `#17171A` · dunkel `#FCFCFA` | 13 weitere Komponenten |
| `--darkgray` | `#333333` · dunkel `#DDDDDD` | 16 weitere Komponenten |
| `--icon-chevron` | im Stylesheet gesetzt (`foundation.scss`) | Callouts |
| `--light` | `#FCFCFA` · dunkel `#16171A` | 11 weitere Komponenten |
| `--tpl-col-left-bg` | `var(--light)` = `#FCFCFA` | Explorer, Die Navigation |
| `--tpl-col-left-height` | `calc(100dvh - var(--tpl-header-h) - 2 * v…` | nur hier |
| `--tpl-col-left-mask` | `var(--tpl-fade-mask)` | nur hier |
| `--tpl-col-left-position` | `sticky` | nur hier |
| `--tpl-col-right-bg` | `var(--light)` = `#FCFCFA` | nur hier |
| `--tpl-col-right-height` | `calc(100dvh - var(--tpl-header-h) - 2 * v…` | nur hier |
| `--tpl-col-right-mask` | `var(--tpl-fade-mask-end)` | nur hier |
| `--tpl-col-right-position` | `sticky` | nur hier |
| `--tpl-fade` | `14px` | nur hier |
| `--tpl-fade-mask` | im Stylesheet gesetzt (`foundation.scss`) | nur hier |
| `--tpl-fade-mask-end` | im Stylesheet gesetzt (`foundation.scss`) | nur hier |
| `--tpl-focus-color` | `var(--secondary)` = `#1463A3` | plugin-forms |
| `--tpl-focus-offset` | `2px` | 3 weitere Komponenten |
| `--tpl-focus-width` | `2px` | 3 weitere Komponenten |
| `--tpl-footer-bg` | `var(--light)` = `#FCFCFA` | nur hier |
| `--tpl-footer-inline-pad` | `var(--tpl-space-lg)` = `1.5rem` | nur hier |
| `--tpl-header-h` | im Stylesheet gesetzt (`layout.scss`) | Explorer, Die Navigation |
| `--tpl-header-pad` | im Stylesheet gesetzt (`layout.scss`) | Kopfbereich |
| `--tpl-icon-sm` | `0.95rem` | 3 weitere Komponenten |
| `--tpl-leading-normal` | `1.6` | Die Navigation, plugin-forms |
| `--tpl-leading-snug` | `1.4rem` | 5 weitere Komponenten |
| `--tpl-motion` | `150ms ease` | 13 weitere Komponenten |
| `--tpl-page-fade` | `24px` | Kopfbereich |
| `--tpl-radius-md` | `8px` | 16 weitere Komponenten |
| `--tpl-radius-sm` | `4px` | 8 weitere Komponenten |
| `--tpl-rule` | `var(--lightgray)` = `#DDDDDD` | 18 weitere Komponenten |
| `--tpl-rule-control` | `color-mix(in srgb, var(--gray) 70%, var(-…` | 12 weitere Komponenten |
| `--tpl-rule-strong` | `var(--gray)` = `#5F5F5F` | 6 weitere Komponenten |
| `--tpl-rule-width` | `1px` | 23 weitere Komponenten |
| `--tpl-space-lg` | `1.5rem` | 11 weitere Komponenten |
| `--tpl-space-md` | `1rem` | 16 weitere Komponenten |
| `--tpl-space-sm` | `0.75rem` | 10 weitere Komponenten |
| `--tpl-space-xs` | `0.5rem` | 17 weitere Komponenten |
| `--tpl-surface-tint` | `var(--highlight)` = `rgba(42, 78, 108, 0.10)` | 13 weitere Komponenten |
| `--tpl-target` | `44px` | 13 weitere Komponenten |
| `--tpl-text-base` | `1rem` | 4 weitere Komponenten |
| `--tpl-text-xl` | `1.4rem` | Der Sprachumschalter |

*Diese Tabelle ist erzeugt: Sie wird aus den Stylesheets gelesen, nicht von Hand gepflegt.*
<!-- QuartzControl:variables:end -->
