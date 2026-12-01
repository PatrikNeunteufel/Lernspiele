# Entscheidvorlage TB1 — Zifferntastatur in eigenen Behältern

> **Stand:** entschieden a, umgesetzt (Patrik, LERN_Session50, 2026-12-01)  
> **Gehört zu:** LERN-55, Wunsch an den Rahmen in `docs/eulenpfad/bildhoehe_offen.md`; `docs/eulenpfad/rahmen.md` Abschnitt 20

## Ort und heutiger Wortlaut

`eulenpfad/spiele/gemeinsam/stil.css`, Regeln (2) und (3); rahmen.md Abschnitt 20: „Breit und quer steht die Zifferntastatur rechts
neben der Aufgabe — nur, wenn sie direkt in der Spielfläche steht. Sonst bleibt sie als Leiste unten im Bild […]. Ein Spiel, das die
Tastatur in einen eigenen Behälter setzt, bekommt (2) und (3) nicht und ordnet selbst.“

## Problem

Sechs von 52 Spielen mit Zifferntastatur setzen sie in einen eigenen Behälter. Drei bauen Regel (2) mit eigenem CSS nach
(platzhalter-geschichten, rechentrick-detektiv, wuerfel-zaehler), drei zeigen die Tastatur auch breit unter der Aufgabe
(rest-raetsel je nach Aufgabe, sachaufgaben-kompass, zeit-schaetzer). Regel (3) fehlt allen sechs: Auf dem Handy bleibt die
Tastatur nicht unten im Bild stehen.

Dazu ein Befund am Rahmen: `spiel.js` setzt für das schwebende 💡 `display: flow-root` als Stil am Element. Erscheint die Tastatur
erst in einem späteren Schritt direkt in der Spielfläche, schlägt dieser Stil das Raster von Regel (2), und sie steht darunter. Heute
trifft das kein gemessenes Spiel, wohl aber jedes, das umgestellt wird.

## Messung (LERN_Session50)

Die sechs Spiele, alle Stufen, vier sichtbare Flächen, jede Ziehung bis zum Lösen gespielt. Heute: zwei Ziehungen (Handy und Tablet
hoch der drei engsten Spiele drei). a und b wurden in der Seite nachgestellt, b mit drei Ziehungen und mit behobenem Stil.

| Zielgrösse | heute | a Tastatur direkt in die Spielfläche | b Klasse am Behälter |
|---|---|---|---|
| Tastatur breit rechts (Tablet quer, Laptop) | 3 Spiele, rest-raetsel selten | 6 Spiele, in jedem Stand | 6 Spiele, in jedem Stand |
| Tastatur auf dem Handy unten fest | keins | alle 6 | alle 6 |
| Tastatur über dem Rand (Handy), vor dem Lösen | 0 (nur nach dem Lösen bis 42 px, zählt nicht: ÜL1 a) | 0 | 0 |
| Aufgabe über dem Rand | 0 | Rechentrick-Detektiv 6 px Handy, 7 px Tablet hoch | Würfel-Zähler 16 px, Rechentrick-Detektiv 6 und 7 px |
| seitlich | 0 | 0 | nicht ausgewertet |
| Platz unter der Aufgabe, Laptop, Rest-Rätsel | 3 px | 170 px | 51 px |
| Platz unter der Aufgabe, Laptop, Sachaufgaben-Kompass | 41 px | 85 px | 4 px |

Die Werte je Fläche streuen mit der zufälligen Aufgabe. Die 6 und 7 px entstehen aus dem Innenabstand der festen Leiste.

**Reichweite:** Zufallsaufgaben; nur Zifferntastaturen (`LS.tastatur`), die Buchstabentastatur von Geheimschrift-Knacker ist nicht
gemeint; die Tastatur-Stände enthalten auch den Stand nach dem Lösen.

## Optionen

- **a (Empfehlung):** „Die Zifferntastatur steht immer direkt in der Spielfläche (`ctx.flaeche`); ein Spiel mit Schritten nimmt sie beim
  Wechsel selbst weg. Der Rahmen setzt `flow-root` für 💡 als Klasse, damit Regel (2) gilt. `pruefe_spiele.js` meldet eine Tastatur an
  anderer Stelle als Fehler.“ Die sechs Spiele werden umgestellt, ihr nachgebautes CSS fällt weg, der Rest über dem Rand
  (Rechentrick-Detektiv) wird im Spiel behoben.
- **b:** „Ein Behälter mit eigener Zifferntastatur trägt die Klasse `.mit-tastatur`; Regeln (2) und (3) gelten auch für ihn.“
- **c:** „Ein Spiel, das die Tastatur in einen eigenen Behälter setzt, ordnet sie selbst (wie heute).“

## Warum die Empfehlung

- **Vorweg:** Heute sieht kein Kind etwas Falsches; keine Aufgabe und keine Tastatur ragt vor dem Lösen über den Rand. Es geht um
  Einheitlichkeit und Wartung, die Dringlichkeit ist gering. Auf dem Laptop sind die Tasten rechts schmaler (241 bis 340 statt 560 px
  für fünf Tasten), wie in den 46 übrigen Spielen.
- **Ausschlag:** a hat eine einzige Regel statt zwei und lässt sich prüfen; 46 von 52 Spielen halten sie schon, Probe-Stempel auch mit
  Schritten. Sie stellt die Aufgabe über die ganze linke Spalte und lässt mehr Luft auf dem Laptop als b. Sie behebt dazu den Fehler mit `flow-root`, der sonst auf das nächste Spiel wartet.
- **Für b spricht:** je Spiel nur eine Klasse, kein Aufräumen beim Schrittwechsel. Es wiegt weniger, weil nur der Behälter zum Raster
  wird (die Aufgabe darüber bleibt in voller Breite), der Platz knapper ist (Würfel-Zähler 16 px über dem Rand) und `pg-bereich` in
  Platzhalter-Geschichten gar keine Aufgabe enthält, also eigenes CSS behielte.
- **Für c spricht:** heute ragt nichts über den Rand, und es kostet nichts. Dagegen tragen drei Spiele Kopien derselben Regel, und der
  Fehler mit `flow-root` bleibt liegen.
- **Kippen würde sie,** wenn beim Umstellen mehr als Rechentrick-Detektiv über den Rand ragte oder eine Tastatur beim Schrittwechsel
  stehen bliebe, was die geführte Runde der Tests zeigen muss.
