---
title: Code
description: Inline, Blöcke, Sprachlabel und der Kopier-Button.
section: 5 – Die Gestaltung
tags:
  - gestaltung
  - im-inhalt
  - code
translationKey: gestaltung/im-inhalt/code
---

## Inline

**Von Haus aus** ein Kasten mit Rahmen. **In dieser Vorlage** eine Tönung ohne Rahmen — genug zur
Trennung, zu wenig zur Unterbrechung. Etwas kleiner gesetzt (0.9em), weil die Mono neben
der Textschrift sonst zu groß wirkt.

## Blöcke

Die Fläche kommt von der Vorlage, nicht vom Syntax-Thema: `keepBackground: false` sorgt dafür, dass
shiki nur die Zeichenfarben setzt. Nur so passt der Block in beiden Farbschemata.

Sie ist **heller als die übrige Tönung** und hat dafür im Theme „QuartzHub Basis“ einen eigenen
[[7-nachschlagen/01-glossar#Token|Token]] (`--code-background`, hell `#F0F0EE`, dunkel `lightgray`). Ein Block ist eine große Fläche,
und die Tönung, die für ein Wort Inline-Code richtig ist, macht aus zwanzig Zeilen eine graue
Platte. Gemessen, was das bringt:

| Farbe | auf `lightgray` | auf der helleren Fläche |
| --- | --- | --- |
| Text (`#24292E`) | 10,80 : 1 | 12,85 : 1 |
| Blau (`#005CC5`) | 4,63 : 1 | 5,51 : 1 |
| Violett (`#6F42C1`) | 4,79 : 1 | 5,71 : 1 |
| Orange (`#E36209`) | 2,57 : 1 | 3,06 : 1 |

Bezahlt wird das mit Trennung: Die Fläche steht nur noch 1,11 : 1 gegen den Seitengrund statt
1,32 : 1. Deshalb bekommt der Block einen Rahmen in `lightgray`, der Farbe, die sonst seine Füllung
wäre.

## Fünf Farben des Syntax-Themas sind korrigiert

Der hellere Grund reichte nicht. Gezählt wurde deshalb über die **ganze gebaute Site**: jeder
`--shiki-light`- und `--shiki-dark`-Wert auf allen 333 Seiten, mit seiner Häufigkeit und seinem
[[7-nachschlagen/01-glossar#Kontrast|Kontrast]] gegen die Codefläche. Fünf Paare fielen durch:

| Farbe | wofür | vorher | jetzt |
| --- | --- | --- | --- |
| `#22863A` hell | Zeichenketten, Tags (206×) | 4,05 : 1 | `#1F7A35` — 4,73 : 1 |
| `#D73A49` hell | Schlüsselwörter (112×) | 4,01 : 1 | `#CA2938` — 4,74 : 1 |
| `#E36209` hell | Konstanten, CSS-Variablen (82×) | 3,06 : 1 | `#B04C07` — 4,74 : 1 |
| `#6A737D` hell | Kommentare (4×) | 4,22 : 1 | `#636B74` — 4,74 : 1 |
| `#6A737D` dunkel | Kommentare (4×) | 2,82 : 1 | `#949CA4` — 4,88 : 1 |

Jede Korrektur behält Farbton und Sättigung und ändert nur die Helligkeit — `github-light` liest
sich weiterhin als `github-light`. Es ist dasselbe, was diese Vorlage mit Quartz' Callout-Farben
tut.

> [!note] Wie das technisch geht
> shiki schreibt die Farbe **inline an jedes einzelne `<span>`**
> (`style="--shiki-light:#E36209;--shiki-dark:#FFAB70;"`). Mit dem Theme gelten dessen Code-Farben,
> in Obsidians Namen: `--code-keyword` für Schlüsselwörter, `--code-string` für Zeichenketten und so
> weiter. Die korrigierten Werte stehen dort. Dieselben fünf Korrekturen stehen auch in
> `content.scss`, für eine Website ohne Theme; dort überschreiben sie die *Variable* mit
> `!important`, weil eine Inline-Deklaration sonst gewinnt.

Lange Zeilen brechen nicht um, sondern scrollen im Block.

## Das Sprachlabel

Oben links steht die Sprache — als `::before` im [[7-nachschlagen/01-glossar#Stylesheet|Stylesheet]], nicht als Element. Es landet damit
nicht in einer Kopie und nicht in der Vorlesereihenfolge.

## Der Kopier-Button

**Von Haus aus** erscheint er nur beim Überfahren mit dem Zeiger — auf einem Smartphone ist er damit
unerreichbar.

**In dieser Vorlage** erscheint er bei [[7-nachschlagen/01-glossar#Hover|Hover]], **bei Fokus** und **dauerhaft auf Geräten ohne
Zeiger** (`@media (hover: none)`). Er misst 44 px, während das Symbol darin klein bleibt. Versteckt
wird er über `opacity`, nie über `display` — sonst wäre er für die Tastatur gar nicht da.

Und er ist **nur das Symbol**: kein Rahmen, keine Fläche. Sein Zustand ist die Farbe des Symbols,
von `gray` auf `dark`.

> [!bug] Die Ausnahme von der Schichtungsregel
> „Alles in `custom.scss` steht ungeschichtet und gewinnt deshalb gegen die Plugin-Stile“ — für
> Komponenten-CSS stimmt das, für **Ressourcen-Stylesheets** nicht. Quartz liefert die Gestaltung
> dieses Buttons in `static/resource-style-….css` aus, ungeschichtet und *nach* `index.css`
> verlinkt. Bei gleicher Spezifität gewinnt damit die spätere Regel:
>
> ```css
> .clipboard-button { float: right; border: 1px solid; border-color: var(--dark);
>                     background-color: var(--light); margin: .3rem; padding: .4rem }
> ```
>
> Gemessen an der gebauten Seite: Der Button meldete weiterhin einen 1-px-Rahmen und `--light`
> dahinter, obwohl jede Regel dieser Vorlage `border: none` und `background: transparent` sagte.
> Ein Nachfahre im Selektor (`pre .clipboard-button`) entscheidet es.

## Hervorgehobene Zeilen

Fläche **und** Balken links. Eine Tönung allein ist auf einem ohnehin getönten Block zu schwach.

<!-- QuartzControl:variables:start -->
## Welche Variablen hier greifen

Diese 18 Variablen liest der Abschnitt `body-code` in `content.scss`. Ändern lassen sie sich in QuartzHub unter *Stile → Variablen* — ohne eine Zeile CSS.

| Variable | Wert | gilt außerdem für |
| --- | --- | --- |
| `--codeFont` | `"Noto Sans Mono", ui-monospace, SFMono-Re…` | 5 weitere Komponenten |
| `--dark` | `#17171A` · dunkel `#FCFCFA` | 13 weitere Komponenten |
| `--gray` | `#5F5F5F` · dunkel `#A1A1A1` | 21 weitere Komponenten |
| `--headerFont` | `"Noto Sans", system-ui, "Segoe UI", Robot…` | 12 weitere Komponenten |
| `--secondary` | `#1463A3` · dunkel `#699DC3` | 19 weitere Komponenten |
| `--tpl-accent-bar` | `3px` | 5 weitere Komponenten |
| `--tpl-motion` | `150ms ease` | 13 weitere Komponenten |
| `--tpl-radius-md` | `8px` | 16 weitere Komponenten |
| `--tpl-rule` | `var(--lightgray)` = `#DDDDDD` | 18 weitere Komponenten |
| `--tpl-rule-width` | `1px` | 23 weitere Komponenten |
| `--tpl-space-2xs` | `0.25rem` | 14 weitere Komponenten |
| `--tpl-space-lg` | `1.5rem` | 11 weitere Komponenten |
| `--tpl-space-md` | `1rem` | 16 weitere Komponenten |
| `--tpl-surface` | `var(--lightgray)` = `#DDDDDD` | 7 weitere Komponenten |
| `--tpl-surface-tint` | `var(--highlight)` = `rgba(42, 78, 108, 0.10)` | 13 weitere Komponenten |
| `--tpl-target` | `44px` | 13 weitere Komponenten |
| `--tpl-text-xs` | `0.78rem` | 10 weitere Komponenten |
| `--tpl-tracking-caps` | `0.06em` | 3.1 – Bases |

Diese 14 Variablen setzt das Theme „QuartzHub Basis“, in Obsidians Namen. Auch sie stehen unter *Stile → Variablen*; ein neuer Wert kommt ins Theme und gilt damit auch in Obsidian.

| Variable | Wert |
| --- | --- |
| `--code-background` | `color-mix(in srgb, var(--background-modif…` · dunkel `var(--background-modifier-border)` |
| `--code-comment` | `#636B74` · dunkel `#949CA4` |
| `--code-function` | `#6F42C1` · dunkel `#B392F0` |
| `--code-important` | `#B04C07` · dunkel `#FFAB70` |
| `--code-keyword` | `#CA2938` · dunkel `#F97583` |
| `--code-operator` | `#CA2938` · dunkel `#F97583` |
| `--code-property` | `#005CC5` · dunkel `#79B8FF` |
| `--code-punctuation` | `var(--text-normal)` = `#333333` |
| `--code-radius` | `var(--radius-s)` |
| `--code-size` | `0.9em` |
| `--code-string` | `#032F62` · dunkel `#9ECBFF` |
| `--code-tag` | `#1F7A35` · dunkel `#85E89D` |
| `--code-value` | `#005CC5` · dunkel `#79B8FF` |
| `--code-white-space` | `pre` |

*Diese Tabellen sind erzeugt: Sie werden aus den Stylesheets und dem Theme gelesen, nicht von Hand gepflegt.*
<!-- QuartzControl:variables:end -->
