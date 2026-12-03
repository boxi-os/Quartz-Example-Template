---
title: Tabellen und Medien
description: Zwei Elemente, die die Spalte sprengen wollen.
section: 5 – Die Gestaltung
tags:
  - gestaltung
  - im-inhalt
translationKey: gestaltung/im-inhalt/tabellen-und-medien
---

## Tabellen

**Von Haus aus** rahmt Quartz die Tabelle und setzt Innenabstände direkt am Element.

**In dieser Vorlage** gibt es keine senkrechten Linien und keinen Außenrahmen: eine Haarlinie unter
jeder Zeile, und die letzte Zeile verliert ihre Linie. Der Kopf steht halbfett in der
Überschriftenschrift und bricht nicht um. Diese Regeln, und die für Bilder, Einbettungen und
eingebettete Notizen weiter unten, stehen im Theme „QuartzHub Basis“ und gelten auch in Obsidian.

Das Scrollen liegt auf dem Container, den Quartz um jede Tabelle legt — **nicht auf der Tabelle
selbst.** Der naheliegende erste Versuch (`display: block; overflow-x: auto` auf dem `<table>`)
zerlegt das Tabellenlayout: Beim Bauen rutschten dadurch Schlüssel und Werte der
Eigenschaften-Tabelle übereinander.

## Bilder

Zarter Rahmen und runde Ecken. Ohne Rahmen sieht ein Bild mit weißem Hintergrund auf dem warmen
Grund dieser Seite wie ein Loch aus.

Eine ausdrücklich gesetzte Breite (`![[bild.png|300]]`) bleibt erhalten; die Vorlage begrenzt nur
nach oben.

## Einbettungen

Ein `iframe` bekommt `aspect-ratio: 16/9`. Ohne diese Regel fällt es in einer Grid-Zelle auf null
Höhe zusammen — was genau dann passiert, wenn die Seite ein eigenes Raster verwendet, also in dieser
Vorlage überall.

## Transkludierte Notizen

Gestrichelter Balken und getönte Fläche: Man soll sehen, wo fremder Inhalt anfängt und aufhört.
**Von Haus aus** ist eine Einbettung optisch nicht vom umgebenden Text getrennt.

<!-- QuartzControl:variables:start -->
## Welche Variablen hier greifen

Diese 2 Variablen liest der Abschnitt `body-media` in `content.scss`. Ändern lassen sie sich in QuartzHub unter *Stile → Variablen* — ohne eine Zeile CSS.

| Variable | Wert | gilt außerdem für |
| --- | --- | --- |
| `--tpl-radius-md` | `8px` | 16 weitere Komponenten |
| `--tpl-surface` | `var(--lightgray)` = `#DDDDDD` | 7 weitere Komponenten |

Diese 11 Variablen setzt das Theme „QuartzHub Basis“, in Obsidians Namen. Auch sie stehen unter *Stile → Variablen*; ein neuer Wert kommt ins Theme und gilt damit auch in Obsidian.

| Variable | Wert |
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

*Diese Tabellen sind erzeugt: Sie werden aus den Stylesheets und dem Theme gelesen, nicht von Hand gepflegt.*
<!-- QuartzControl:variables:end -->
