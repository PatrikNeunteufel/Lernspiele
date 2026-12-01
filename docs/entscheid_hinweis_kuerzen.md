# Entscheidvorlage HF1 — Hinweis nach einem Fehler kürzen

> **Stand:** entschieden a, umgesetzt (Patrik, LERN_Session50, 2026-12-01)  
> **Gehört zu:** LERN-55 (ganze Aufgabe im Bild), `docs/eulenpfad/rahmen.md` Abschnitt 20, `docs/eulenpfad/bildhoehe_offen.md`

## Ort und heutiger Wortlaut

`eulenpfad/spiele/gemeinsam/spiel.js`, `euleZeile`; `rahmen.md` Abschnitt 20 (BH2 a): „In der Runde zeigt die Blase höchstens
zwei Zeilen; ist der Text länger, steht ‚…‘ und ▾, Antippen klappt auf und zu. Ein Hinweis nach einem Fehler steht immer ganz,
🗣️ liest immer alles.“

## Problem

Ein langer Hinweis macht die Blase auf dem Handy höher und schiebt die Aufgabe nach unten. Der Wunsch aus LERN_Session48 lautete:
höchstens drei bis vier Zeilen ganz, der Rest aufklappbar.

## Messung (LERN_Session50)

Alle 175 Spiele, alle sechs Stufen, erster falscher Handgriff mit `LS.pruefung.zug(false)`; derselbe Hinweis ganz und auf 2, 3 und 4
Zeilen gekürzt, jeweils nachdem sich die Grafik (`LS.restHoehe`) angepasst hat. Gemessen mit einer Kopie von `tools/bildhoehe.js`.

| Gerät | Ziehungen | mit Hinweis | Zeilen |
|---|---|---|---|
| Handy 375×660 | 2100 (2 je Seite) | 1966 in 170 Spielen | 1–2: 685 · 3: 773 · 4: 353 · 5: 100 · 6 und mehr: 55 |
| Tablet quer 1024×690 | 1050 (1 je Seite) | 984 in 170 Spielen | 1: 904 · 2: 80 |

Auf dem Tablet quer ragt die Aufgabe mit Hinweis nie über den Rand. Auf dem Handy:

| Hinweis | Aufgabe über dem Rand | Hinweise teilweise verdeckt |
|---|---|---|
| ganz (heute) | 11 von 1966 Ziehungen, 10 Spiele, höchstens 66 px | 0 |
| höchstens 4 Zeilen | 9, 8 Spiele | 155 (8 %) in 41 Spielen |
| höchstens 3 Zeilen | 6 Ziehungen, 5 Spiele | 508 (26 %) in 98 Spielen |
| höchstens 2 Zeilen | 3, 2 Spiele | 1281 (65 %) in 150 Spielen |
| nur kürzen, wenn es dadurch passt (gerechnet) | 3, 2 Spiele | 8 (0,4 %) in 8 Spielen |

Zwei Spiele bleiben in jedem Fall über dem Rand: Weather-Report s5 (schon ohne Hinweis 46 px) und Komma-Messband s6 (41 px, gleich
mit jeder Länge). Sie brauchen eine eigene Behebung (BH3 a). Die übrigen acht: Trenn-Schere s5 (40 px), Plan-Leser s5 (37),
Uhr-Werkstatt s6 (36), Malkreuz s6 (20), Auge-Entdecker s6 (18), Gedicht-Baukasten s6 (15), Komma-Jagd s2 (10), Lese-Detektiv s6 (7).

**Reichweite:** nur der erste falsche Handgriff, nicht spätere Schritte; Zufallsaufgaben mit zwei Ziehungen; Tablet hoch und Laptop
nicht gemessen; 5 Spiele zeigten keinen Hinweis dieser Art.

## Optionen

- **a (Empfehlung):** „Ein Hinweis nach einem Fehler steht ganz, solange die Aufgabe im Bild bleibt. Ragte sie dadurch über den Rand,
  zeigt die Blase so viele Zeilen, wie passen, mindestens zwei, dazu ‚…‘ und ▾; Antippen klappt auf. Passt die Aufgabe auch mit zwei
  Zeilen nicht, steht der Hinweis ganz. 🗣️ liest immer alles.“
- **b:** „Ein Hinweis nach einem Fehler zeigt höchstens drei Zeilen, dazu ‚…‘ und ▾; Antippen klappt auf. 🗣️ liest immer alles.“
- **c:** „Ein Hinweis nach einem Fehler steht immer ganz (wie heute). Hinweise sind so kurz geschrieben, dass sie auf dem Handy
  höchstens vier Zeilen brauchen; was dann noch über den Rand ragt, passt das Spiel selbst an (BH3 a).“

## Warum die Empfehlung

- **Ausschlag:** a behebt dieselben acht Spiele wie eine feste Kürzung auf zwei Zeilen und verdeckt dabei 8 statt 1281 Hinweise. Der
  Hinweis ist der Moment, in dem das Kind lernt; eine feste Grenze (b) verdeckt ihn in 26 % der Fälle, fast immer ohne Not, und lässt
  fünf Spiele über dem Rand. Auch das Ende des Hinweises kann die Hilfe tragen („Wie viel fehlt von 67 bis 70? Zähle weiter.“).
- **Für b spricht:** überall gleich hohe Blase, einfache Regel. Es wiegt weniger, weil der Preis viele verdeckte Hinweise sind.
- **Für c spricht:** kurze Texte sind für Kinder besser, und nichts wird je verdeckt. Vier Zeilen allein beheben aber nur zwei der zehn
  Spiele; acht blieben einzeln anzupassen, und jeder neue lange Hinweis bringt das Problem zurück. Kürzere Texte lohnen sich
  unabhängig davon für die längsten (Kompass s6 zehn Zeilen, Rede-Zeichen s3 acht).
- **Kippen würde sie,** wenn die Messung in späteren Schritten viele Überläufe zeigte (dann wiegt eine gleichmässige Höhe mehr, b)
  oder wenn Kinder ▾ nach einem Fehler nicht finden (dann c).
