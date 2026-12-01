# Entscheidvorlage SW1 — Schrittwechsel in der Blase

> **Stand:** entschieden a, umgesetzt (Patrik, LERN_Session50, 2026-12-01)  
> **Gehört zu:** LERN-55, Wunsch an den Rahmen in `docs/eulenpfad/bildhoehe_offen.md`; früherer Entscheid EU1 a (LERN_Session48)

## Ort und heutiger Wortlaut

`eulenpfad/spiele/gemeinsam/spiel.js` (`ctx`); `docs/eulenpfad/rahmen.md` sagt zum Wechsel zwischen den Schritten einer Aufgabe
nichts. EU1 a: „In Würfel-Zähler, Probe-Stempel und Sachaufgaben-Kompass sagt die Eule beim nächsten Schritt kurz ‚Genau! …‘“; das
baut jedes Spiel selbst mit `ctx.sag(…, "gut")`.

## Problem

Wechselt eine Aufgabe nach einem Fehler zur nächsten Frage, steht oben noch der Hinweis zur vorigen: In Weather-Report s6 fragt das
Spiel nach dem Wetter, die Eule sagt „Achte auf die Zahl vor ‚degrees‘“. Das Kind bezieht den Hinweis auf die neue Frage.

## Messung (LERN_Session50)

Alle 175 Spiele, sechs Stufen, Handy 375×660, eine Ziehung je Seite (1050): ein falscher Handgriff, danach bis zu vier richtige. „Neue
Frage“ heisst: der Text von `.frage` oder `.auftrag` in der Spielfläche hat sich geändert.

| Fall | Seiten | Spiele |
|---|---|---|
| Hinweis nach dem Fehler | 986 | 169 |
| danach noch richtige Handgriffe vor dem Lösen | 277 | 86 |
| Hinweis steht nach einem richtigen Handgriff noch | 225 | 74 |
| neue Frage | 55 | 17 |
| **neue Frage und noch der alte Hinweis** | **44** | **14** |

Die 14 Spiele: rechenprobe, morphem-schere, pflanzen-bestimmer, weather-report, korrektur-stift, hoer-reporter, wortarten-probe,
platzhalter-geschichten, gefuehle-radar, geschichten-ordner, hoer-geschichte, quader-volumen, gattungs-kenner, figuren-spiegel.
In den übrigen 60 Spielen mit stehendem Hinweis bleibt die Frage gleich (Sortieren, Ausfüllen, Sudoku); dort gilt er oft weiter
(„Es fehlen noch 2 Schnitte“). Über dem Rand war wegen des alten Hinweises nur Gefühle-Radar s5 (5 px).

**Reichweite:** eine Ziehung; Spiele, deren Frage anders heisst als `.frage` oder `.auftrag`, sind nicht erkannt; nur Handy.

## Optionen

- **a (Empfehlung):** „Wechselt eine Aufgabe zur nächsten Frage, ruft das Spiel `ctx.teilGeschafft(satz)`. Steht noch ein Hinweis
  nach einem Fehler in der Blase, sagt die Eule den Satz, ohne Angabe ‚Genau! Weiter geht’s.‘; ohne stehenden Hinweis sagt sie nur
  einen angegebenen Satz. `pruefe_spiele.js` meldet als Fehler, wenn die Frage wechselt und der alte Hinweis noch steht.“ Die Sätze
  aus EU1 a bleiben.
- **b:** „Der Rahmen leert einen stehenden Hinweis selbst, sobald sich der Text einer `.frage` oder eines `.auftrag` in der
  Spielfläche ändert, und zeigt ‚Weiter geht’s.‘“
- **c:** „Jedes Spiel mit mehreren Fragen sagt beim Wechsel selbst einen Satz (`ctx.sag(…, "gut")`), wie nach EU1 a.“

## Warum die Empfehlung

- **Ausschlag:** Nur das Spiel weiss, wann eine Frage beantwortet ist. a sagt das ausdrücklich, das Kind hört eine Bestätigung, und
  die Prüfung hält die Regel auch für neue Spiele. Der Wert der Messung (44 Seiten, 14 Spiele) soll auf 0 gehen.
- **Für b spricht:** kein Spiel muss geändert werden, und neue sind von selbst dabei. Es wiegt weniger, weil der Rahmen einen Wechsel
  nur am Text errät: Zählt eine Frage mit („noch 2 Fehler“), ginge ein gültiger Hinweis verloren, und Fragen mit anderer Klasse
  bemerkt er nicht. Wie oft das vorkäme, ist nicht gemessen.
- **Für c spricht:** kein neuer Baustein, jeder Satz passt zum Spiel. Es wiegt weniger, weil genau so 14 Spiele übersehen wurden; die
  passenden Sätze erlaubt auch a.
- **Kippen würde sie,** wenn die Frage in den betroffenen Spielen immer sauber als eigene `.frage` wechselt und sonst nie ihren Text
  ändert (dann b).
