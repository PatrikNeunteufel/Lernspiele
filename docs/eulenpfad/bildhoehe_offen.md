# Ganze Aufgabe im Bild — offene Punkte (Stand LERN_Session48, 2026-11-19)

Entscheide BH1 a, BH2 a, BH2-T a, BH3 a sind umgesetzt (rahmen.md Abschnitt 20). Gemessen mit `tools/bildhoehe.js`
(Zufallsaufgaben, Streuung um einige Dutzend Pixel). Zahlen: wie weit die **Aufgabe selbst** (ohne Tipp-Zeile) über den
unteren Rand ragt, in px, höchster Wert über die gemessenen Stufen.

## Stand LERN_Session48 (2026-11-19)

Gemessen mit `--schritte` (ZU1 a, jede Ziehung bis zum Lösen gespielt; alle 175 Spiele mit Zug). Der Stand nach dem
lösenden Handgriff zählt nicht (ÜL1 a). Vor den Behebungen, alle Spiele, Handy und Tablet quer, zwei Ziehungen: 113 Seiten
in 53 Spielen über dem Rand (5 beim Laden, 48 nach dem falschen Handgriff, 60 in späteren Schritten), ohne den Stand nach
dem Lösen 98 Seiten in 50 Spielen. Behoben in 52 Spielen (Liste im CHANGELOG, LERN_Session48); danach je Paket auf vier
sichtbaren Flächen mit drei Ziehungen keine Aufgabe über dem Rand, nichts seitlich. Nicht neu gemessen: die übrigen
123 Spiele seit der Messung vom Morgen (dort ohne Überlauf).

Wünsche an den Rahmen aus den Behebungen (offen, je ein Entscheid):
- **Hinweis nach einem Fehler kürzen:** erledigt 2026-12-01 (LERN_Session50, HF1 a;
  [Vorlage mit Messung](../entscheid_hinweis_kuerzen.md)): gekürzt wird nur, wenn die Aufgabe dadurch ins Bild passt.
  Drei Spiele, denen Kürzen nicht half, sind im selben Zug behoben (Handy 375×660): Weather-Report s5 (82 px) und s6
  zweite Frage (153 px), Komma-Messband s6 (41 px), Plan-Leser s6 „Weg beschreiben“ (123 px; damit keine Ausnahme mehr).
- **Schrittwechsel in der Blase:** eine Aufgabe mit mehreren Schritten behält den Fehlerhinweis des vorigen Schritts;
  heute sagt jedes Spiel selbst etwas (EU1 a: Würfel-Zähler, Probe-Stempel, Sachaufgaben-Kompass, Rechentrick-Detektiv).
  Vorschlag eines Agenten: `ctx.schritt()` leert oder kürzt die Blase.
- **Tastatur rechts daneben für eigene Behälter:** Regel (2) in `stil.css` greift nur bei `.karte > div > .tastatur`;
  Würfel-Zähler und Rechentrick-Detektiv bauen sie nach. Vorschlag: Klasse `.mit-tastatur` am Behälter (gehört zu
  Punkt 5 unten, Tastatur-Anordnung für eigene Tastaturen).
- **Erledigtes als eine Zeile, Antippen zeigt sie ganz:** Figuren-Spiegel, Hör-Geschichte und Hör-Reporter bauen es je
  selbst.
- **`--wahl-breite` nur auf dem Handy:** `LS.auswahl` setzt die Breite am Element; Wörter-Brücke und Kulturen-Koffer
  brauchen dafür `!important`.
- **`LS.restHoehe` nach einem Fehler:** in Diagramm-Wahl s6 blieb das Diagramm einmal gross, obwohl die Aufgabe 14 px
  überlief (in einem zweiten Lauf richtig nachgemessen) — vermutlich gemessen, bevor die Blase fertig gewachsen war.
  Nicht nachgestellt.
- **Messung „geschrumpft“:** misst eine Grafik in einer Rasterspalte gegen das Elternelement, nicht gegen die Spalte
  (Befund Hebel-Wippe).
- **💡 in einer schmalen Spalte** (Kompass, 120 px): zerreisst den Text der Frage.

## Messung LERN_Session43 (2026-11-15)

Alle 175 Spiele, sechs Stufen, die vier Geräte von BH1 a, **fünf Ziehungen je Seite** (21 000 Messungen, rund 2,5 h),
mit dem Werkzeug nach den Behebungen dieser Sitzung (Messbrowser ohne Stimmen-Meldung). Aufgabe selbst über dem Rand:
43 Einträge. Davon die begründeten Ausnahmen von Punkt 4 (plan-leser Weg beschreiben Handy bis 307, diagramm-wahl s5
Tabelle 453, glace-kombinator s5/s6 bis 196, quader-volumen s4/s6 bis 172, hebel-wippe s6 27, kakao-weg s6 bis 27,
malkreuz s6 43) und vier an der Schwelle (3 px). Seitlich: gemeinde-helfer s6 Tablet 7 px. Keine geschrumpfte Grafik.

Neu über dem Rand — *erledigt 2026-11-15 (LERN_Session43)*, mit einer Nachmessung derselben 17 Spiele (fünf Ziehungen,
alle Stufen und Geräte): die Aufgabe selbst ragt in keinem mehr über den Rand, ausser den Ausnahmen von Punkt 4
(plan-leser Weg beschreiben Handy 259, glace-kombinator s6 Handy 53) und bionik-paare s2/s3 3 px (Schwelle, unverändert).
- **punkte-blitz** (s4 Handy 161, Vergleich bis 20): Zehnerfelder auf der Seite kleiner, links und rechts nebeneinander.
- **laerm-waechter** (s5 Handy und Laptop 102, „Welcher Teil des Ohrs macht das?“): 👂 in der Zeile des Satzes, Ohr-Bild
  nach der Bildhöhe, auf dem Handy Antworten 52 px und Satz enger.
- **lese-detektiv** (s6 Handy 78, Laptop 20): breit Text links, Frage und Antworten rechts; Handy Text 17 px, enger.
- **glace-kombinator** (Kleider-Sets zählen s3/s4 Handy 66, Glace aus fünf Sorten 20; in der Nachmessung Kleider-Sets
  finden s2 71): Gruppen, Sorten, Stückknöpfe, Anzeige und Abstände auf dem Handy enger. Ausnahme s6 (vier Gruppen) jetzt
  bis 53–97 statt 196 px.
- **gedicht-baukasten** (s3 quer 52, Gedicht mit zwei oder drei Strophen): breit je Strophe eine Spalte in einer Reihe,
  gestrichelt getrennt — die Aufgabe fragt nach „der zweiten Strophe“, die Reihenfolge muss eindeutig bleiben.
- **plan-leser** (s1–s4 Handy bis 46; s6 Laptop 35 Weg beschreiben): Handy Plan nach `100vh − 620px` (mindestens 180 px),
  Legende 15 px; breit bei Weg beschreiben Plan kleiner, Seite breiter, Beschreibungen 17 px (zwei statt drei Zeilen).
- **gefuehle-radar** (s6 Handy 36): Gefühlspaare mit Bild neben dem Text, Geschichte enger.
- **schweiz-karte** (s6 Laptop 32, quer 13): Karte mit Antworten nach `100vh − 435px` (zweizeilige Kantonsnamen).
- **rede-zeichen** (s5 Handy 31): Abstände und Zeichen-Tasten (50 px) enger.
- **taschengeld-planer** (s3 Handy 29, s2 13): Handy die fünf Waren als Zeilen (Bild, Name, Preis; in zwei Spalten fand
  „Füllerpatronen“ neben dem Bild keinen Platz), Anzeige 56 px.
- **bruch-werkstatt** (s5 Laptop 27): Streifen nach der Bildhöhe.
- **bionik-paare** (s6 Handy 23): langer Auftrag bei neun Karten 17 px.
- **mittelwert-waage** (s3/s6 Handy 13): Anzeige 56 px, Säulennamen enger.
- **geschichten-ordner** (s6 Handy 9), **tonleiter-treppe** (s1 quer/Laptop 6; Breite setzt `treppeSvg` je Treppe nach
  Seitenverhältnis und Bildhöhe), **blutkreislauf-lotse** (s3 Handy 4): enger bzw. nach der Bildhöhe.
- **gemeinde-helfer** (seitlich Tablet 7, „Gemeindeverwaltung“ in 24 px breiter als die Spalte): bei langen Namen
  breitere Spalten.

Rohdaten (gitignored): `.temp/bildhoehe/alle_2026-11-15.json`, `neu_nachher.json`, `glace_nachher.json`.

## Messung LERN_Session42 (2026-11-14)

Alle 175 Spiele, sechs Stufen, die vier Geräte von BH1 a (Handy 375×812, Tablet 768×1024, quer 1024×768, Laptop
1366×768; nicht die sichtbare Fläche von GR1 a) — 4200 Seiten, mit dem Werkzeug nach LERN_Session41 (Handy und Tablet
ohne Tastenmarken). Die 30 auffälligen Spiele zweimal nachgemessen. Das Werkzeug misst nur die **erste** Aufgabe jeder
Stufe; welche das ist, entscheidet der Zufall. Darum unten getrennt: über den Rand in allen drei Läufen, und nur bei
einer Aufgabenart (in einem oder zwei Läufen). Zahlen in px, höchster Wert der drei Läufe. Seit BW1 a misst das
Werkzeug jede Seite mehrmals (`--ziehungen`, Vorgabe 5) — die Liste ist mit einer Ziehung je Lauf entstanden.

**In allen drei Läufen über dem Rand:**

| Spiel | Stufe | Gerät: px | Was |
|---|---|---|---|
| weather-report | s5 | Handy 123, quer 134, Laptop 134 | Stadtplan zum Weg (rund 420 px hoch); dazu die Meldung „Stimme hat nicht gesprochen“ im Messbrowser |
| hoch-tief-ohr | s6 | quer 12, Laptop 12 | — |
| braille-finger | s5 | quer 8, Laptop 8 | — |
| fahrplan-rechner | s4 | Handy 8 | — |
| koordinaten-schatz | s2 | Laptop 7 | (s3, s4 bis 8 in ein oder zwei Läufen) |
| son-lauscher | s6 | Handy 5 | — |

weather-report s5: *erledigt 2026-11-14 (LERN_Session42)* — breit und quer Plan neben Bild, Knopf und Frage, bis 820 px
Bildhöhe Plan enger und Bild mit „nochmal“ in einer Zeile; mit gewöhnlicher Sprechblase Handy 45 px Luft, 1024×768 und
Laptop 165 px. `bildhoehe.js` meldet auf dem Handy noch 19 px: die Meldung „Stimme hat nicht gesprochen“ des Messbrowsers
(rund 64 px höher als die gewöhnliche Blase).

kulturen-koffer: *erledigt 2026-11-14 (LERN_Session42)* — Ursache war keine Höhe des Spiels: Zeichnungen der
Bildersammlung mit eigener Klasse (`LS.bild(b, "kk-bild")`) bekamen die Grössenregel nicht und wurden so breit wie die
Karte (bis 700 px hoch; „Woher wissen wir das?“ und „Gab es das schon?“). Regel in `stil.css` an `.gezeichnet`; danach
acht Ziehungen je Stufe und Gerät: nirgends mehr über dem Rand. Dieselbe Regel betraf die Erdzeit-Leiter (`ez-bild`).

Fünf Spiele aus der Liste unten: *erledigt 2026-11-15 (LERN_Session43)* — nachgemessen mit acht Ziehungen je Stufe
(s1–s6) und Gerät; die Aufgabe selbst ragt in keinem der fünf mehr über den Rand.
- **fledermaus-forscher** (Jahr, fünf Karten): unter 820 px Bildhöhe Fledermaus neben dem Satz, auf dem Handy kleiner.
- **hello-dialog** (s5 Lücke): breit und quer Dialog links, Antworten rechts (`.hd-blasen` mit `margin-inline: 0`,
  sonst schrumpfen die Blasen im Raster); Handy Antwortzeilen 52 px.
- **netz-falter** (Quadernetze bis neun Felder hoch): Netz nach der Bildhöhe, `max(260px, calc(100vh - 370px))`, mit
  Ja/Nein oder Körpern darunter `max(220px, calc(100vh - 480px))`.
- **sachaufgaben-kompass** (s4 Lagerkasse, s2 Rechenwege): mit Tabelle oder Diagramm breit und quer die Daten rechts
  (`.kompass-raster`, 💡 über `data-tipp-ziel`); Handy Tabelle enger, „Prüfen“ neben dem Schritt, Rechenwege zweispaltig,
  wenn der längste in eine halbe Zeile passt (gemessen, 16 px).
- **diagramm-detektiv**: Tablet hoch Frage und Antworten unter Tabelle und Diagramm über die ganze Breite (vorher
  251 px); Handy Diagramm mit Zifferntastatur nach der Bildhöhe (die Regel `min-width` unter 820 px hob die Breite auf),
  Tabelle mit Diagramm enger. Neben einem Diagramm steht die Tabelle oder Strichliste auf dem Handy **quer** (Entscheid
  DD1 a, 2026-11-15: eine Spalte je Kategorie, Bild und Name oben, Anzahl oder Striche darunter, `querTabelle`; vorher bei
  fünf Kategorien bis 114 px über dem Rand). Doppelte Säulen mit Tastatur (s6, Mo–Fr): Diagramm etwas kleiner (240 px
  auf 812 px Bildhöhe). Die Achsenzahlen sind auf dem Handy damit rund 8 px hoch (vorher knapp 9 px) — beim Ansehen der
  Lesbarkeit im Blick behalten.

`tools/bildhoehe.js` hält je Ziehung den Anfang des Aufgabentexts im JSON fest (Feld `text`). Rohdaten (gitignored):
`.temp/bildhoehe/fuenf_vorher.json`, `fuenf_nachher.json`.

Übrige Spiele der Liste: *erledigt 2026-11-15 (LERN_Session43)* — neu gemessen (alle Stufen, fünf Ziehungen), behoben,
nachgemessen; die Aufgabe selbst ragt in keinem mehr über den Rand. Bionik-Paare und Schriftlich-Werkstatt lagen in
einzelnen Ziehungen auf 3 px (an der Schwelle; in Stichproben höchstens 2 px), unverändert.
- **Messbrowser ohne Stimmen-Meldung:** `bildhoehe.js` startet Chrome mit `--autoplay-policy=no-user-gesture-required`.
  Vorher meldete die Eule in jedem Spiel mit Fremdsprachen-Stimme „Stimme hat nicht gesprochen (not-allowed)“ — eine
  Blase rund 64 px höher als die gewöhnliche. Au-Café (136 px), Calendrier (58), Quelle heure (27) und Son-Lauscher (5)
  standen deswegen in der Liste; Calendrier und Son-Lauscher passen ohne Änderung.
- **rechen-maschine** (s6 Weiche, Handy 100, Tablet 51 px): Eingang → Frage überall in einer Zeile (Pfeil in der Mitte),
  Handy Frage über die Restbreite, Hinweis 15 px, Notizen mit zweizeiliger Beschriftung neben dem Feld, Anzeige 56 px.
- **wassertropfen-reise** (Handy bis 85 px): 💡 in der Frage (`data-tipp-ziel`, vorher eigene Zeile über der Grafik),
  Grafik auf dem Handy nach `calc(100vh − 610px)` (mit 500 px griff die Formel bei 812 px nicht), Antworten 50 px.
- **zahlen-baukasten** (s6 Handy 53 px): Anzeige 56 px, Bausteine 40 px hoch — auch vier Reihen passen.
- **zehntel-lupe** (s5/s6 Tablet hoch 37 px): drei Strahlen nach der Bildhöhe.
- **quelle-heure** (Handy 23, Laptop 14 px): Uhr nach `calc(100vh − 510px)`, Satzknöpfe auf dem Handy 54 px.
- **hundertertafel** (s5/s6 quer/Laptop 21 px): Zeile „Seite … bis …“ zählt in der Feldgrösse mit (`--oben`).
- **fahrplan-rechner** (Handy 20 px): Fahrplanzeilen enger.
- **au-cafe** (s4 Handy bis 73 px bei sechs Zeilen, quer 6 px): Handy und niedrige Bildschirme Satzknöpfe 54 px, Bild
  neben dem Wort, Blasen und Abstände enger.
- **hoch-tief-ohr** (s6 quer/Laptop 12 px): Notenblatt nach der Bildhöhe.
- **kompass** (Laptop 12, Tablet 7, Handy 4 px): Weg beschreiben breit mit engeren Antworten, Plan auf Tablet und Handy
  bei langen Antworten etwas kleiner.
- **braille-finger** (s5 quer/Laptop 8 px), **koordinaten-schatz** (quer/Laptop 7–8 px), **znueni-teller** (s6 quer/Laptop
  8, Handy 14 px), **finger-zaehler** (s1/s2 Handy 3–5 px): Grafik bzw. Bild nach der Bildhöhe oder etwas kleiner.

Rohdaten (gitignored): `.temp/bildhoehe/rest_vorher.json`, `franz_vorher.json`, `rest_nachher.json`.

**Nur bei einer Aufgabenart** (in den anderen Läufen passt dieselbe Stufe):
kulturen-koffer quer s5/s6 443, s4 298, Handy s5 238, Tablet s4/s6 134 · plan-leser Handy s6 333, s5 288, s1–s3 bis 53,
Laptop s6 56 (s5/s6 Weg beschreiben: Ausnahme Punkt 4) · diagramm-wahl Handy s5 473, s6 119, s1 32 (s5 Tabelle:
Ausnahme) · quader-volumen Handy s4 128, s6 30 (s4 zerlegen: Ausnahme) · sachaufgaben-kompass quer s4 108, Handy s4 91,
Laptop s4 89, Handy s2 31 · netz-falter Handy s5 103, Laptop s6 70, quer s5 48 · diagramm-detektiv Tablet s5 101, Handy
s6 79, s3–s5 49 · hello-dialog quer/Laptop s5 88, Handy s5 27 · fledermaus-forscher Laptop s5 87, Handy s4–s6 47 ·
calendrier Handy s5 58 (Stimme fehlt im Messbrowser) · au-cafe Handy s4 56, s6 29 · rechen-maschine Tablet s6 51
(dreimal dieselbe Aufgabe zuerst; eine andere passt mit 334 px Luft) · kompass Laptop s5 38 · zehntel-lupe Tablet s5/s6
37 · wassertropfen-reise Handy s6 33, s2 23 · quelle-heure Handy s3 27, quer s4 15, Laptop s6 15 · bionik-paare Handy s6
23 · hundertertafel quer/Laptop s5 21 · unter 15: znueni-teller, geschichten-ordner, finger-zaehler, zahlen-baukasten,
schriftlich-werkstatt.

**Seitlich:** prozent-bruecke Handy s6 17 px, quader-volumen Handy s3 4 px — je in einem Lauf, in beiden Nachmessungen
nicht. **Einzelwerte ohne Wiederholung:** hundertertafel quer s4 1023 px, zahlen-baukasten quer s3 678 px (je ein Lauf;
bei hundertertafel ragt in allen Stufen bei 1024×768 nur die Tipp-Zeile 54 px über den Rand, die Aufgabe nicht).

**Grafik geschrumpft (H1 a):** 15 Handy-Seiten gemeldet (Runden-Rutsche, Dezimal-Rutsche, Zehntel-Lupe,
Zahlenstrahl-Pfeil, Zeitstrahl-Sortierer, Rhythmus-Leser) — alle mit `width: 100%`, auf dem Handy also nach der
**Breite** kleiner, nicht nach der Bildhöhe. Das Werkzeug vergleicht den Massstab nur mit 1024×768 und hält das für
Schrumpfen (Fehlmeldung; Session 28 mass das Handy nicht). Behoben mit BW2 a: volle Breite gilt nicht als
geschrumpft, der Massstab ist der des gezeichneten Inhalts (rahmen.md 20).

**Gegenüber Punkt 3 unten (LERN_Session13):** punkte-blitz, laerm-waechter, stromkreis-bauer passen jetzt;
weather-report schlechter (Handy 79 → 123, quer und Laptop 74 → 134); netz-falter Laptop 12 → bis 70 (eine Aufgabenart);
plan-leser Handy 240 → bis 333 (Weg beschreiben).

Rohdaten (gitignored): `.temp/bildhoehe/alle_2026-11-14.json`, `nach_a.json`, `nach_b.json`.

## Entscheid GR1 (Patrik, 2026-11-04)

- **GR1 a gilt:** Ziel ist die sichtbare Fläche im Browser — Handy 375×660, Tablet 768×950 und 1024×690, Laptop
  1366×650. Dazu verdichtet der Rahmen unter 700 px Höhe (Probe `niedrig_probe.css`: Kopfzeile, Eule 40 px, Knöpfe 46 px,
  Abstände), und ein Knopf ⛶ „Vollbild“ steht auf Geräten mit Maus unter 650 px Höhe in der Kopfzeile.
  **Umsetzung in der nächsten Sitzung** (Wunsch Patrik: aktuelle Arbeiten fertig, dann neu).
- **GR1 b zurückgestellt:** Alles auch bei 1000×500 ohne Vollbild (Laptop mit 200 % Skalierung) — „kann später
  vielleicht auf b geändert werden, aktuell so bleiben“.

Gemessen (Spiele, deren Aufgabe selbst über den Rand ragt):

| sichtbare Fläche | heute | mit Verdichtung unter 700 px |
|---|---|---|
| Handy 375×660 | 62 | 30 |
| Tablet hoch 768×950 | 3 | – |
| Tablet quer 1024×690 | 13 | 0 |
| Laptop 1366×650 | 25 | 4 |
| 1000×500 (GR1 b, zurückgestellt) | 124 | 74 |
| 1000×600 (Vollbild) | – | 20 |

## Offen

1. **GR1 a umsetzen:** Verdichtung unter 700 px in `stil.css`, Vollbild-Knopf, Messgeräte der sichtbaren Fläche als
   Vorgabe in `tools/bildhoehe.js` — *erledigt 2026-11-16 (LERN_Session45, Abschnitt „Sichtbare Fläche LERN_Session45“
   unten)*; Runde je Spiel für den Rest *erledigt 2026-11-17 (LERN_Session46, Abschnitt „Rest je Spiel“ unten)*, offen
   dort fünf kleine Reste, Entscheid K1 (Kakao-Weg) und die Wünsche an den Rahmen R1–R6.
2. **Rest auf der sichtbaren Handy-Fläche** (mit Verdichtung gemessen): gefuehle-radar 92, calendrier 91 (Stimme fehlt im
   Messbrowser), gerecht-teiler 76, diagramm-detektiv 71, geheimschrift-knacker 70, kakao-weg 67, malkreuz 65,
   kiosk-kasse 60, glace-kombinator 58, hebel-wippe 55, quader-volumen 50, bionik-paare 48, roboter-pfad 44,
   punkte-blitz 41, tier-sortierer 39, znueni-teller 38, zahlenmauer 36, gattungs-kenner 30, zufalls-skala 30,
   reim-paare 21, au-cafe 20, braille-finger 20, schwimmt-sinkt 20, rhythmus-diktat 18, rechen-maschine 18,
   taschengeld-planer 16, gemeinde-helfer 14, zahlenhaus 12, flaechen-pixel 6, blutkreislauf-lotse 3.
   Laptop 1366×650: rhythmus-leser 20, stromkreis-bauer 19, braille-finger 11, tier-sortierer 5. — *erledigt 2026-11-17
   (LERN_Session46: Rest je Spiel, Rahmen R1–R6, Reste; heutiger Stand im Abschnitt „Stand LERN_Session46“ unten).*
3. **Rest auf Bildschirmgrössen** (ohne Leisten, alle Stufen): plan-leser Handy 240, weather-report Handy 79 / quer und
   Laptop 74, punkte-blitz Handy 65, laerm-waechter quer 55, stromkreis-bauer quer 14, netz-falter Laptop 12. —
   *erledigt 2026-11-17 (LERN_Session46, neu gemessen, Abschnitt „Stand LERN_Session46“ unten).*
4. **Begründete Ausnahmen der Bau-Helfer** (BH3) — *erledigt 2026-11-15 (LERN_Session44, Abschnitt „Ausnahmen
   geprüft LERN_Session44“ unten).*
5. **Wünsche an den Rahmen** (aus BH3): Baustein „Element an die restliche Höhe anpassen“ für Grafiken (statt
   `100vh − …px` je Spiel) — *erledigt 2026-11-16 (LERN_Session45, `LS.restHoehe`, Abschnitt „Restliche Höhe“ unten)*; Tastatur-Anordnung (2)/(3) auch für eigene Tastaturen (Geheimschrift-Knacker); Baustein
   „Bild links, Rest rechts“ für breit und quer; allgemeine Grösse für `.knopf.klein`.
6. **Sachaufgaben-Kompass, Ergebnis-Schritt auf dem Handy:** läuft schon ohne Notizen über (s3–s6 55–270 px, die
   Zifferntastatur nicht ganz im Bild); mit Notizen auch s2 (39–77 px). Das Messwerkzeug sieht es nicht, weil es nur
   den ersten Schritt misst (Befund Notiz-Paket A). Zu entscheiden: Notizen auf dem Handy in s2 lassen; den
   Ergebnis-Schritt selbst verdichten. — *erledigt 2026-11-17 (LERN_Session46, Entscheid SK2 a, Abschnitt
   „Sachaufgaben-Kompass, Ergebnis-Schritt“ unten).*
7. **Messwerkzeug:** *erledigt 2026-11-15 (LERN_Session42 BW1 a: `--ziehungen`, Vorgabe 5; LERN_Session43 Messbrowser ohne
   Stimmen-Meldung; LERN_Session44 `--text` misst eine Aufgabenart gezielt; LERN_Session45 `--arten` misst eine Liste
   von Arten in einem Lauf, rahmen.md 20).*

## Ausnahmen geprüft LERN_Session44 (2026-11-15)

Gemessen mit fünf Ziehungen je Seite, alle Stufen und Geräte, nach den Umbauten mit zehn bis zwölf Ziehungen. Zahlen:
Aufgabe selbst über dem Rand auf dem Handy, vorher → nachher.
- **hebel-wippe** s6 27 → passt: Das Bild beginnt oben beim höchsten Inhalt samt Platz für die Neigung (`reserviere` in
  `wippe()`); über niedrigen Klötzen standen bis 70 px leer. Ein neuer Klotz hält Platz für den höchsten frei.
- **malkreuz** s6 43 → passt: Auftrag ohne „Malkreuz-Rätsel:“ auf dem Handy (eine Zeile), enger.
- **zahlen-baukasten** s6 11 → passt: ausgeschriebene Bausteine enger, Anzeige 48 px.
- **kakao-weg** s6 59 → passt (Schritte ordnen): leere Ablage als schmaler Balken, Produktkopf kleiner, Schritte 44 px
  hoch; Tablet hoch Abstand 6 px (Ein Schritt am falschen Platz, 10 px).
- **quader-volumen** s4 106 → passt: Zerlegen mit beiden Körpern nebeneinander, Name und Notiz brechen unter dem Körper
  um (vorher untereinander, weil die Namenszeilen zu breit waren).
- **plan-leser** Weg beschreiben s5/s6 259 → höchstens 8 (1 von 12): Legende in einer Spalte neben dem Plan (links und
  rechts vom Plan blieben je 90 px leer), Beschreibungen 16 px linksbündig, Frage 18 px; alle drei Beschreibungen
  bleiben zum Vergleichen zugleich im Bild.
- **diagramm-wahl** s1 32 (neu) → passt: fünf Bildantworten in drei Spalten.
- **diagramm-detektiv**: seit DD1 a (LERN_Session43) keine Ausnahme mehr.

- **diagramm-wahl** s5 Tabelle → drei Diagramme 484 → passt (Entscheid 1 a, Patrik 2026-11-15): auf dem Handy
  Tabelle quer (eine Spalte je Kategorie, wie DD1 a) und die Diagramme zum Blättern mit den Reitern A B C, Tippen auf
  das gezeigte Diagramm wählt es; 💡 in der Frage (`data-tipp-ziel`). Tablet und breit unverändert.
- **glace-kombinator** s6 Kleider-Sets mit vier Gruppen 53 → passt (Entscheid 2 a, Patrik 2026-11-15): auf dem Handy
  die Regel „Ein Set: …“ links neben der Anzeige unter den Gruppen (`.gl-antwort`), Anzeige 48 px; Stücke mit 6 px
  Abstand, damit vier in eine Zeile passen. Vorher lag die Anzeige halb unter der Tastatur.

- **quader-volumen** s6 Aquarium 19 und zwei Quader zusammen 30 → höchstens 3 px (1 von 15, Schwelle), dann in 15
  Ziehungen passt: beide Körper nach der Bildhöhe, nie unter 80 % ihrer Zeichnung (`nachHoehe`, `--vb-h`); Anzeige
  neben den Notizen 56 statt 76 px, Notizfelder 28 px, Frage enger. Tablet hoch neu gefunden: Vergleichen s6 mit einem
  Körper in cm (40 cm · 50 cm · 40 cm) ohne Höhengrenze 583 px hoch, Aufgabe bis 376 px darunter — jetzt höchstens
  260 px, beide Körper nebeneinander. Dazu Beschriftungen links aus dem Bild („0.5 dm“ unter schmalen Körpern,
  „💧 2.5 dm“): Rand links nach der Textbreite (`koerperSvg`), in 29 Zeichnungen aller Stufen keine mehr ausserhalb.
- **plan-leser** „Was ist zwischen …?“ s3/s6 Handy 19 bzw. 55 → passt (15 Ziehungen, dazu im Browser 375×870 und
  375×932): bis 860 px Bildhöhe steht bei allen Aufgaben mit Antworten die Legende in einer Spalte neben dem Plan
  (Plan 172 px, Legende 14 px einzeilig); darüber der Plan unter der Frage nach `100vh − 680px` statt 620 px (mit 620
  ragte „zwischen“ bei jeder Höhe gleich weit über). Weg beschreiben nimmt die Legende daneben immer. Die Legende brach
  mit 15 px in der schmalen Spalte um (Schrift der Spielseiten ist Segoe UI, nicht Nunito) — die Nachmessung
  „höchstens 8 px“ beim Weg beschreiben war zu günstig; im Browser mit Handy-Emulation bis 57 px, jetzt passt es.
  Ursache der zu günstigen Zahl: die Stichprobe (7 von 24 Ziehungen waren „Weg beschreiben“), nicht das Werkzeug —
  im nachgebauten Messaufbau und mit `--text` misst es mit dem alten Stil dieselben 17–79 px wie der Browser.

Nebenbei gesehen, nicht behoben:
- quader-volumen s5 Handy seitlich 1 px (schon vor LERN_Session44).

## Seltene Aufgabenarten LERN_Session45 (2026-11-16)

Ausgezählt aus der vollen Messung vom 15.11. (`alle_2026-11-15.json`, 20 Ziehungen je Stufe über vier Geräte): Art =
erster Satz nach dem gemeinsamen Anfang aller Ziehungen, Zahlen weggelassen, vier Wörter. Rund 1000 Arten kamen auf dem
Handy höchstens einmal, 451 nie. Gemessen mit `tools/bildhoehe.js --arten` auf allen vier Geräten:
- **A:** 452 Arten in 82 Spielen (Seiten mit 2–8 Arten) gezielt, je 2 Ziehungen; die 33, die in 25 Versuchen auf
  einem Gerät nicht kamen, nach einer Korrektur des Werkzeugs (Leerraum im Muster) nochmals. Übrig nicht gemessen:
  teddy-versteck s5 «Setz den Teddy unter» auf Handy und Tablet, sieben Arten nur auf einem Teil der übrigen Geräte.
- **B:** 400 Seiten in 125 Spielen, deren Arten sich am Text nicht trennen lassen (mehr als acht Arten, oder Arten nur
  durch Zahlen verschieden), je 10 Ziehungen.
- Nicht erfasst: Arten, die am 15.11. in keiner der 20 Ziehungen einer Stufe kamen.

Gefunden (Aufgabe selbst über dem Rand), vorher → nachher (mit `--text` bzw. 12 Ziehungen nachgemessen):
- **zeitstrahl-sortierer** s6 Handy Ereignisse ordnen 89–100 → passt: Karten auf dem Handy mit Bild links, Jahrzahl
  und Ereignis rechts (vier Karten untereinander mit Bild, Jahrzahl und zwei Zeilen Text).
- **calendrier** s5/s6 Handy „c’est quel jour ?“ in Monaten mit sechs Wochen 33 → passt: Monatsblatt zum Ansehen
  enger (Zellen 28 statt 34 px), Wochentags-Knöpfe 50 px.
- **gedicht-baukasten** s6 Handy Vers in einem Gedicht mit Strophen antippen 38 → passt: Vers-Knöpfe 17 px, Zeilenhöhe
  1,3, Gedicht mit 10 px Rand.
- **auge-entdecker** s3 Tablet quer und Laptop „Was passiert mit der Pupille?“ mit langem Satz 13 → passt: Satz in der
  halben Breite 21 px (mit 26 px drei Zeilen).
- **kompass** s6 Handy gedrehte Karte mit drei Schritten 4 → passt: Frage 6 px Abstand.
- **bruch-rechteck** s1 Handy „feiner geteilt“ mit Tastatur 3 → passt: Tafel 76 statt 82 % breit.
- **bionik-paare** s2 Handy lange Erfindung 3 → passt (höchstens −77 px): Vorbild → Erfindung nebeneinander.
- **sachaufgaben-kompass** s2 Handy 11 in 1 von 10 Ziehungen — nicht nachgestellt: in 26 weiteren Ziehungen, auch mit
  derselben Geschichte, höchstens −37 px.

## Sichtbare Fläche LERN_Session45 (2026-11-16, GR1 a)

Umgesetzt: (4) in `stil.css` unter 700 px Höhe (Kopfzeile mit 40-px-Knöpfen, Eule 40 px, Blase 15 px, Knöpfe und
Tasten 46 px, Abstände), ⛶ Vollbild in der Kopfzeile auf Geräten mit Maus unter 650 px, `tools/bildhoehe.js` misst als
Vorgabe die sichtbare Fläche. Die Probe `niedrig_probe.css` aus LERN_Session13 war nicht mehr da; neu nach ihrer
Beschreibung. Gemessen vor dem Einbau mit `--css` auf demselben Code, Stufen s1 s3 s6, drei Ziehungen
(`sicht_vorher_2026-11-16.json`, `sicht_probe_2026-11-16.json`). Spiele mit der Aufgabe selbst über dem Rand:

| sichtbare Fläche | vorher | mit Verdichtung |
|---|---|---|
| Handy 375×660 | 118 | 68 |
| Tablet hoch 768×950 | 14 | 12 (über 700 px, unverändert — Streuung) |
| Tablet quer 1024×690 | 36 | 0 |
| Laptop 1366×650 | 72 | 12 |

Streuung mit drei Ziehungen: dieselbe Seite bis 62 px verschieden (Schriftlich-Werkstatt s6 Tablet hoch −31 / 31,
dort wirkt die Verdichtung nicht); sechs Spiele erscheinen darum mit Verdichtung neu in der Liste.

Rest (höchster Wert in px):
- **Handy 375×660:** gedicht-baukasten 153, geheimschrift-knacker 100, kakao-weg 98, zahlenmauer 90, zufalls-skala 87,
  gerecht-teiler 84, roboter-pfad 78, gemeinde-helfer 74, preis-tabelle 73, calendrier 73, kompass 72,
  zahlenraetsel-tresor 69, tier-sortierer 69, erdzeit-leiter 68, kiosk-kasse 67, malkreuz 66, rechen-maschine 66,
  fahrplan-rechner 66, wassertropfen-reise 65, energie-wandler 64, diagramm-detektiv 63, zahlenhaus 62, flaechen-pixel 62,
  mittelwert-waage 58, flaechenmass-treppe 57, platzhalter-geschichten 57, reim-paare 55, sachaufgaben-kompass 55,
  rhythmus-diktat 54, gefuehle-radar 54, znueni-teller 53, zahlen-waage 49, plan-leser 48, glace-kombinator 47,
  kulturen-koffer 47, pflanzen-bestimmer 45, bionik-paare 44, himmels-forscher 42, schwimmt-sinkt 42, stromkreis-bauer 42,
  blutkreislauf-lotse 41, geschichten-ordner 38, stufenzahl-schieber 37, wortarten-probe 37, quader-volumen 37,
  diagramm-wahl 37, hundertertafel 33, punkte-blitz 33, taschengeld-planer 33, velo-tabelle 32, frueher-heute 32,
  speicher-leiter 32, wuerfel-zaehler 32, zahlen-baukasten 27, fledermaus-forscher 27, zeitstrahl-sortierer 27,
  parallelwort-bruecke 26, spiegel-raster 25, bruch-rechteck 24, laerm-waechter 22, gattungs-kenner 19,
  schriftlich-werkstatt 18, koordinaten-schatz 17, zehner-ergaenzer 15, son-lauscher 14, hebel-wippe 11, hello-dialog 8,
  ziffernkarten 6.
- **Tablet hoch 768×950:** fahrplan-rechner 71, geheimschrift-knacker 65, kakao-weg 56, zahlenmauer 47, preis-tabelle 47,
  malkreuz 45, schriftlich-werkstatt 31, quader-volumen 28, steine-fangen 23, zahlen-baukasten 9, bruch-rechteck 5,
  flaechenmass-treppe 3.
- **Laptop 1366×650:** begriffs-geodreieck 40, geschichten-ordner 37, tier-sortierer 36, rhythmus-diktat 34,
  hello-dialog 34, kakao-weg 32, reim-paare 26, znueni-teller 26, tageslauf-sonne 24, gattungs-kenner 23,
  schriftlich-werkstatt 14, uhr-werkstatt 9.
- Tablet quer 1024×690: keins.

Das Umschalten ins Vollbild ist im Browser der App nicht prüfbar (die Anfrage kommt nie zurück); Knopf, Platz und
Sichtbarkeit nach Höhe und Maus geprüft.

## Restliche Höhe LERN_Session45 (2026-11-16)

Auszählung vorher (Handy 375×660, ungünstigste Ziehung je Spiel): von 68 Spielen über dem Rand hatten 16 eine Grafik
ab 100 px, nur bei 8 hätte das Verkleinern der Grafik allein gereicht; dafür trugen 32 Spiele 63 geschätzte Abzüge
`100vh − …px`, nach GR1 a alle zu gross. Entscheid Patrik: Baustein zuerst. `LS.restHoehe(el)` (rahmen.md 20) setzt
`--rest-h`; umgestellt (Agenten je Gruppe, nachgeprüft): auge-entdecker, blutkreislauf-lotse, braille-finger,
bruch-rechteck, bruch-werkstatt, diagramm-detektiv, diagramm-wahl, erdzeit-leiter, finger-zaehler, flaechen-pixel,
geheimschrift-knacker, hebel-wippe, hoch-tief-ohr, hundertertafel, koenig-falle, kompass, koordinaten-schatz,
laerm-waechter, mittelwert-waage, netz-falter, pentomino-puzzle, plan-leser, quader-volumen, quelle-heure, roboter-pfad,
schriftlich-werkstatt, schweiz-karte, spiegel-raster, steine-fangen, stromkreis-bauer, tonleiter-treppe, uhr-werkstatt,
wassertropfen-reise, wetter-jahreszeiten, zehntel-lupe. Keine `100vh − …px` mehr in den Spielseiten. Nebenbei:
Koordinaten-Schatz Tafel auf dem Laptop 378 statt 280 px breit (Spalten `1fr` mit Mindestinhalt), behoben.

Schlussmessung (alle Spiele, Stufen s1 s3 s6, drei Ziehungen, ein Lauf allein; `sicht_rest_2026-11-16.json`) gegen
die Messung mit Verdichtung vor dem Baustein — Spiele mit der Aufgabe über dem Rand:

| sichtbare Fläche | vor dem Baustein | nachher | davon umgestellte Spiele |
|---|---|---|---|
| Handy 375×660 | 68 | 60 | 20 → 13 |
| Tablet hoch 768×950 | 12 | 9 | 5 → 0 |
| Tablet quer 1024×690 | 0 | 0 | 0 → 0 |
| Laptop 1366×650 | 12 | 8 | 2 → 0 |

Auf dem Handy höher nach dem Umbau: uhr-werkstatt, kompass, zehntel-lupe, quader-volumen — gezielt nachgemessen (mit
`--arten`, alter Stil über `--css`): andere Aufgabenarten gezogen; wo die Aufgabe überläuft, steht die Grafik schon an
der Untergrenze (Uhr 180 px, Plan 200 px, Lupe 100 % Breite, Körper 0,8 der Zeichnung). Die Seite selbst ragt jetzt öfter
bis 19 px über (Tablet quer 7 → 34 Seiten): `--rest-h` rechnet bis zur Karte, der untere Rand der Bühne (12 px) bleibt
darunter — die Aufgabe ist im Bild.

Messwerkzeug: Bei vier Läufen gleichzeitig auf denselben Server kamen einzelne Ziehungen mit 150–1400 px und einmal die
Startseite statt des Spiels; allein gemessen keine.

## Rest je Spiel LERN_Session46 (2026-11-17)

Die 62 Spiele aus der Schlussmessung vom 16.11. (ohne muster-fortsetzer, 1 px), in fünf Gruppen von Agenten bearbeitet:
je eigener Server und Messbrowser, alle sechs Stufen mit fünf Ziehungen vorher und nachher, seltene Arten gezielt mit
`--arten`/`--text`; nur die Spielseiten selbst geändert (CSS, meist unter `@media (max-width: 560px)` mit Höhengrenze; JS
nur `LS.restHoehe` oder `data-tipp-ziel` an wenigen Stellen), Inhalt, Wortlaut und Zahl der Teile unverändert. Berichte und
Messdaten in `.temp/bildhoehe/rest46/` (`bericht_a.md` … `bericht_e.md`). Häufigste Mittel: Bild links neben dem Text statt
darüber, Frage neben Tabelle oder Grafik, Anzeige auf dem Handy 46–56 px statt 76, 💡 in der Frage (`data-tipp-ziel`), wo
er eine Zeile schmaler machte, engere Abstände.

Gemeinsame Nachmessung danach, allein auf einem Server (alle sechs Stufen, drei Ziehungen,
`rest46/gesamt_nachher.json`) — Spiele mit der Aufgabe über dem Rand, von diesen 62:

| sichtbare Fläche | 16.11. | 17.11. |
|---|---|---|
| Handy 375×660 | 60 | 5 |
| Tablet hoch 768×950 | 9 | 0 |
| Tablet quer 1024×690 | 0 | 0 |
| Laptop 1366×650 | 8 | 0 |

Seitlich nirgends, keine geschrumpfte Grafik (auch `mix`, `handy-quer`). Rest auf dem Handy, je in einer von drei Ziehungen:
kakao-weg s6 56 (Schritte ordnen; behoben mit K1 a–K3 a, Abschnitt unten), diagramm-detektiv s4 21 (Säule zeichnen), wassertropfen-reise s6 13,
pflanzen-bestimmer s6 10, erdzeit-leiter s5 7. Dazu aus den Berichten: quader-volumen s6 bis 23 und s4 11 (Körper an der
Untergrenze 0,8 der Zeichnung, Ausnahme LERN_Session44), roboter-pfad s5 2 (Schwelle). Energie-Wandler: fehlender Pfeil
zwischen Wandler und nächster Energie in `ketteEl` (älter) nebenbei behoben, s4/s6 Handy nachgemessen im Bild.

Je Spiel (Handy, höchster Wert vorher → nachher in px; negativ = Platz frei; andere Geräte genannt):
- **Gruppe a:** energie-wandler s6 74 → −76, lange Ketten 111 → −38, Laptop 4 → im Bild · quader-volumen s2 51 → −10,
  s3/s5 37 → −15, s4 59 → 11, s6 74 → 23 · preis-tabelle s1 73 → −66, Tablet 47 → −1 · zahlenhaus 62 → −3 · flaechen-pixel
  62 → 0 · znueni-teller 44 → −82, Laptop 26 → −110 · bionik-paare s6 62 → −76 · glace-kombinator s2 97 → −71, Kleider-Sets
  mit vier Gruppen 76 → −1 · gefuehle-radar 54 → −38 · kulturen-koffer 70 → −53, Laptop 18 → −127 · tageslauf-sonne Laptop
  24 → −11 (`LS.restHoehe`) · calendrier 73 → −38 · zeitstrahl-sortierer 46 → −9.
- **Gruppe b:** geheimschrift-knacker s3 100 → −10 (Tasten 3 × 10, rund 30 px breit, Entscheid G1 a unten) · uhr-werkstatt s6
  74 → −48 · tier-sortierer 72 → −43, Laptop 36 → −26 · mittelwert-waage 42 → −11 · flaechenmass-treppe 57 → −14
  (`LS.restHoehe`) · pflanzen-bestimmer 47 → −23 (einmal 17) · himmels-forscher 42 → −44 · geschichten-ordner 30 → −13,
  Laptop 37 → −19 · roboter-pfad 78 → 2 · fledermaus-forscher 105 → −44 · begriffs-geodreieck Laptop 40 → −10
  (`LS.restHoehe`) · taschengeld-planer 55 → −3 · ziffernkarten 33 → −25.
- **Gruppe c:** punkte-blitz s6 141 → im Bild · gerecht-teiler 84 → −14 · fahrplan-rechner 82 → −3, Tablet 41 → −10
  (Abfahrtstafel jetzt auf allen Geräten quer) · rechen-maschine 70 → −7 · wortarten-probe 66 → −37 · wassertropfen-reise
  65 → 0 · diagramm-detektiv 59 → −7 · reim-paare 55 → −31 · schwimmt-sinkt 42 → −72 · velo-tabelle 32 → −47 ·
  gegenteil-wippe 19 → −113 · satz-reparatur 29 → −71.
- **Gruppe d:** kompass s6 79 → −16 · zahlenmauer 90 → −32, Tablet 47 → −62 · zahlenraetsel-tresor 69 → −91 ·
  sachaufgaben-kompass 76 → −66 (Ergebnis-Schritt nicht umgebaut, Offen 6) · lese-detektiv 54 → −21 · zahlen-waage
  49 → −3 · erdzeit-leiter Ordnen 129 → −10 · stufenzahl-schieber 82 → −1 · speicher-leiter 32 → −20 · frueher-heute
  34 → −54 · schriftlich-werkstatt 18 → −10 · son-lauscher 14 → −20.
- **Gruppe e:** kakao-weg s6 Kreislauf 98 → −34 (Ordnen bis 72, K1) · zufalls-skala 91 → −16 (`LS.restHoehe`) · malkreuz
  66 → 0 · zahlen-baukasten 71 → −59, Tablet 65 → −137 · rhythmus-diktat 54 → −4, Laptop 34 → −62 · gemeinde-helfer 74 → −1 ·
  gattungs-kenner 77 → −42 · zehntel-lupe 38 → −11 · platzhalter-geschichten 57 → −17 · wuerfel-zaehler 32 → −11 ·
  komma-messband 15 → −32 · diagramm-wahl Tablet 55 → −104 (Entscheid 1 a unverändert).

Wünsche an den Rahmen (aus allen fünf Berichten; entschieden und umgesetzt, Abschnitt „Rahmen R1–R6“ unten): (R1) `.anzeige` unter 700 px Höhe niedriger — 17 Spiele
setzen sie jetzt je selbst auf 46–56 px; (R2) leere `.melde-zeile` belegt auf dem Handy 34 px; (R3) „OK ✓“ bricht neben der
Dezimaltaste um (unterste Tastenreihe 62 statt 46 px; in drei Spielen lokal umgangen); (R4) lange Titel brechen auf 375 px
in der Kopfzeile um (+14 px); (R5) Baustein „Antwortknopf mit Bild links“ (in rund zehn Spielen einzeln gebaut); (R6)
oberer Abstand der Tastatur auf dem Handy. Messwerkzeug: Zahlenrätsel-Tresor zieht als erste Aufgabe immer „Bündeln“;
Ablagen, die beim Antippen wachsen (Energie-Wandler, Zeitstrahl-Sortierer, Kulturen-Koffer s6), sieht die Messung nicht.

Entscheide Patrik (2026-11-17), umgesetzt:
- **K1 a — Kakao-Weg s6, acht Schritte:** Die Liste der Schritte scrollt im eigenen Feld (`LS.lesetext`), Produkt, Frage
  und Ablage bleiben stehen, Schrift und Knopfhöhe gleich; beim Ordnen nach jedem Antippen neu eingepasst. Gezielt mit
  `--arten` („Tippe die Schritte“, „falschen Platz“, je 10 Ziehungen): auf allen vier Flächen im Bild.
- **K2 a, K3 a — Kakao-Weg, wachsende Ablage beim Ordnen:** Erst beim Antippen zeigte sich, dass die Ablage je Schritt
  70–100 px wuchs (nach sieben Schritten 641 px; Seite über dem Rand Handy 387, Tablet hoch 166, Laptop 269 px — die
  Messung sieht nur den Anfang). Die Ablage scrollt jetzt im eigenen Feld (Handy höchstens 150, sonst 200 px) und springt
  zum zuletzt gelegten Schritt; `flex-wrap: nowrap`, sonst brechen die Schritte in unsichtbare Spalten um. Je Schritt
  gemessen (Schritt 1–7, je drei bis fünf Wege): Seite auf Handy, Tablet hoch und Laptop bei keinem Schritt über dem
  Rand; Liste Handy 215–301, Tablet 257–394, Laptop 154–265 px. Verworfen: getippte Schritte aus der Liste nehmen und
  Ablage verdichten (ab Schritt 5 wieder 70–117 px über dem Rand).
- **G1 a — Geheimschrift-Knacker, Buchstabentasten auf dem Handy:** bleiben 30 × 44 px in drei Reihen zu zehn, wie die
  Buchstabentastatur eines Handys; die Vorgabe 44 px gilt bei Buchstabentastaturen für die Höhe.

## Rahmen R1–R6 LERN_Session46 (2026-11-17)

Vorher je Wunsch gemessen mit einer Probe, die jede geladene Aufgabe nacheinander mit jeder Variante neu misst (gleiche
Aufgabe, kein Rauschen der Ziehungen; alle Spiele, s1 s3 s6, zwei Ziehungen, Handy, Tablet quer, Laptop;
`.temp/bildhoehe/rahmen46/probe.json`). Entscheide Patrik (alle a), umgesetzt in `stil.css`, `spiel.js`, rahmen.md 20:
- **R1 a — Anzeige** unter 700 px Höhe 52 statt 76 px (Schrift 32 px): wirkt auf dem Handy auf 104 von 1050 Seiten
  (−21 px), auf Tablet quer und Laptop auf 138 (−30 px). Einzelregeln entfernt, wo sie nur Höhe und Schrift setzten (in
  13 Spielen); geblieben sind kleinere (unter 50 px) und eigene Anzeigen (Daten-Detektiv, Zahlenmauer).
- **R2 a — Melde-Zeile** bleibt immer gleich hoch (WZ1 a). Gemessen hätte das Wegfallen 36 px gebracht, aber nur Kindern
  ohne „🙋 Melden“ (unter der 3. Klasse oder ohne Klasse), und die Aufgabe rutschte beim Balken „Weiter“.
- **R3 a — „OK ✓“** auf einer Zeile (`white-space: nowrap`): neben der Dezimaltaste 67 px breit, nichts läuft über,
  Tastenreihe 46 statt 62 px. Umgehung im Quader-Volumen entfernt.
- **R4 a — Titel** passt seine Schrift an (`titelEinpassen` in `spiel.js`, 20 → höchstens 16 px): auf 375 px brachen 33
  von 175 Titeln um, jetzt noch zwei (Zahlenmauer-Baumeister, Koordinaten-Schatzsuche); 14 px je betroffener Seite.
- **R5 a — Baustein „Antwortknopf mit Bild links“** (`opt.bildLinks: true | "eng"` in `LS.auswahl`/`LS.reihenfolge`,
  `LS.bildLinks(box, wie)`, Klassen `bild-links`, `bild-links-eng`; Anordnung immer, flacher Knopf nur auf kleiner
  Fläche; Bildgrösse über `--bild-links-gr`). Umgestellt: Bionik-Paare, Diagramm-Wahl, Fahrplan-Rechner, Gattungs-Kenner,
  Geheimschrift-Knacker, Gemeinde-Helfer, Kakao-Weg, Zufalls-Skala (16 Einzelregeln). Stolperstein: Eine alte Regel nach
  Selektor erfasste mehr Auswahlen als die eine, für die sie geschrieben war (Gattungs-Kenner „drei Merkmale“ ragte
  deshalb 20 px über den Rand, Diagramm-Wahl „Stimmt / Stimmt nicht“) — beim Umstellen jede Auswahl mit passendem Inhalt
  suchen, nicht nur die im Kommentar genannte. Kakao-Weg „In welche Richtung“ ohne Baustein: das Bild „🏠 ➜ 🏭“ ist für
  die linke Spalte zu breit (Tablet quer seitlich 7 px).
- **R6 a — Abstand über der Zifferntastatur** unter 700 px Höhe 8 statt 16 px: wirkt auf 139 Seiten (−8 px);
  Einzelregeln mit 6–8 px in 14 Spielen entfernt, Malkreuz (4 und 10 px) und Platzhalter-Geschichten (0) behalten ihre.

Nachmessung aller Spiele (s1 s3 s6, drei Ziehungen, sechs Flächen; `rahmen46/nachher.json`), danach Gattungs-Kenner und
die Baustein-Spiele über alle Stufen gezielt — Spiele mit der Aufgabe über dem Rand, gegen die Schlussmessung vom 16.11.:

| sichtbare Fläche | 16.11. | 17.11. |
|---|---|---|
| Handy 375×660 | 61 | 4 |
| Tablet hoch 768×950 | 9 | 1 |
| Tablet quer 1024×690 | 0 | 0 |
| Laptop 1366×650 | 8 | 0 |

Rest: Handy plan-leser s6 49 (Weg beschreiben, Ausnahme Punkt 4), hello-dialog s6 8, kiosk-kasse s6 7, flaechen-pixel
s6 1; Tablet hoch malkreuz s6 1. Seitlich nirgends, keine geschrumpfte Grafik (auch `mix`, `handy-quer`).

Voller Eulenpfad-Lauf auf `8f58c33` danach „Keine Fehler.“. Reste gezielt nachgemessen (14 Kandidaten, alle Stufen,
fünf Ziehungen) und unter 700 px Höhe behoben: **jahreskreis** s6 Monate zählen 51 → im Bild (Monate in drei Spalten,
Knöpfe 46 px), **hello-dialog** s5 Lücke 49 → im Bild, s6 Ordnen Laptop 34 → im Bild (Blasen, Szene, „nochmal“ und
Knöpfe enger), **kiosk-kasse** s4 Geld legen 36 → im Bild (leere Kasse 64 px), **au-cafe** s4 bis 35 → im Bild
(Gespräch mit fünf Zeilen; gezielt „francs“ s4–s6, zehn Ziehungen). Daten-Detektiv s4 8 px kam in sechs Ziehungen
nicht mehr. Übrig an der Schwelle: flaechen-pixel s5/s6 1, roboter-pfad s5/s6 2, malkreuz s6 Tablet hoch 1 (Ausnahme).

## Sachaufgaben-Kompass, Ergebnis-Schritt LERN_Session46 (2026-11-17)

Gemessen mit einer vorübergehenden Kopie der Seite, die ihre Aufgabe offenlegt: ein Skript tippt die Vorschritte richtig
an (Angaben, Rechenweg, Zusammenhang) und misst Schritt ③ (je Stufe drei bis vier Ziehungen, Handy, Tablet hoch,
Laptop; zum Vergleich auf derselben Aufgabe die Varianten). Vorher ragte der Schritt auf dem Handy in s2–s6 über den
Rand (s2 1–58, s3 71–177, s4 192–222, s5 53–95, s6 173–255 px; ohne Notizen immer noch bis 184), die Zifferntastatur oft
ganz; Tablet hoch s4 bis 228, Laptop s2–s4 26–98. Verglichen: Text scrollt im eigenen Feld (Handy noch 22–41, s4
unverändert bis 222, weil dort Tabelle oder Diagramm die Höhe machen) gegen nur die nötigen Angaben (Handy höchstens 39).

**Entscheid SK2 a (Patrik, vorgelegt als SK1 — SK1 ist seit LERN_Session14 „Angaben mit Bedeutung“):** Im
Ergebnis-Schritt stehen statt Sachtext und Daten nur die nötigen Angaben als grüne Karten (die das Kind im ersten
Schritt herausgesucht hat; s1, s2, s4 haben keine unnötigen, dort alle), „📄 Text zeigen“ holt Text und Daten zurück.
Notizen bleiben auf dem Handy ab Stufe 2. Auf dem Handy dazu: Angaben 15 px, Schritt einzeilig 14 px, „Text zeigen“
schmal rechts neben den Angaben, Einheiten 46 px, drei Notizfelder in einer Zeile, ein einziges Notizfeld mit der
Teilrechnung links daneben. Nachher (Schlussmessung): Handy, Tablet hoch und Laptop in allen Stufen im Bild, ausser
Handy s6 einmal 11 px (eine von zehn Ziehungen); erster Schritt mit `bildhoehe.js` auf allen vier Flächen im Bild.

## Stand LERN_Session46 (2026-11-17)

Auch die vollen Bildschirmgrössen (BH1 a, ohne Browserleisten) neu gemessen: alle Spiele, s1 s3 s6, drei Ziehungen
(`rahmen46/voll_gross.json`). Aufgabe über dem Rand nur Mittelwert-Türme s6 Handy 375×812 11 px (eine Ziehung);
seitlich liefen Koordinaten-Schatz s1 (2 px, Tafel und Koordinatensystem nach `94vw`/`90vw` statt nach dem Behälter)
und Quader-Volumen s3 (4 px, Antwortzeile mit Notiz; behoben war es nur unter 700 px Höhe) über — beide behoben, über
alle Stufen und acht Flächen nachgemessen ohne seitlichen Überlauf.

Heute über dem Rand, alle Flächen zusammen: plan-leser s6 (Weg beschreiben) und quader-volumen s6 (Körper an der
Untergrenze) als begründete Ausnahmen (Punkt 4); an der Schwelle oder in einer Ziehung von mehreren unter 15 px:
flaechen-pixel, roboter-pfad, malkreuz (Tablet hoch, Ausnahme), mittelwert-waage, quader-volumen s5, preis-tabelle,
sachaufgaben-kompass s6 (Ergebnis-Schritt). Seitlich nirgends, keine geschrumpfte Grafik. Was die Messung nicht sieht:
spätere Schritte einer Aufgabe und Ablagen, die beim Antippen wachsen (Liste im Abschnitt „Rest je Spiel“).

Rest (höchster Wert in px):
- **Handy 375×660:** energie-wandler 139, geheimschrift-knacker 100, punkte-blitz 99, kompass 98, kakao-weg 98,
  zufalls-skala 91, zahlenmauer 90, fahrplan-rechner 75, uhr-werkstatt 74, quader-volumen 74, preis-tabelle 73,
  tier-sortierer 72, rechen-maschine 70, zahlenraetsel-tresor 69, malkreuz 66, sachaufgaben-kompass 65,
  diagramm-detektiv 63, mittelwert-waage 62, zahlenhaus 62, flaechen-pixel 62, flaechenmass-treppe 57, reim-paare 55,
  lese-detektiv 54, rhythmus-diktat 54, gemeinde-helfer 54, zahlen-waage 49, gerecht-teiler 48, pflanzen-bestimmer 45,
  znueni-teller 44, bionik-paare 44, himmels-forscher 42, schwimmt-sinkt 42, erdzeit-leiter 40, gattungs-kenner 40,
  zehntel-lupe 38, stufenzahl-schieber 37, wortarten-probe 37, glace-kombinator 36, gefuehle-radar 35,
  geschichten-ordner 34, roboter-pfad 33, velo-tabelle 32, speicher-leiter 32, platzhalter-geschichten 32,
  wuerfel-zaehler 32, frueher-heute 31, satz-reparatur 29, zahlen-baukasten 27, fledermaus-forscher 27,
  kulturen-koffer 26, gegenteil-wippe 19, schriftlich-werkstatt 18, komma-messband 15, diagramm-wahl 15, son-lauscher 14,
  wassertropfen-reise 12, taschengeld-planer 11, calendrier 9, zeitstrahl-sortierer 8, ziffernkarten 6.
- **Tablet hoch 768×950:** zahlen-baukasten 65, kakao-weg 56, zahlenmauer 47, preis-tabelle 47, malkreuz 45,
  fahrplan-rechner 41, rechen-maschine 26, zahlenhaus 12, flaechenmass-treppe 3.
- **Laptop 1366×650:** geschichten-ordner 37, tier-sortierer 36, rhythmus-diktat 34, reim-paare 26, znueni-teller 26,
  tageslauf-sonne 24, begriffs-geodreieck 20, fahrplan-rechner 18.
- Tablet quer 1024×690: keins.
Bei den umgestellten Spielen in der Handy-Liste liegt der Rest an Untergrenzen (H1 a) oder in Aufgaben ohne Grafik.
