# LERN_Session49_2026-11-20_eulenpfad-reststand

## Schwerpunkt
Patrik fragte zu Beginn, ob der Eulenpfad „so ziemlich fertig“ sei. Lage: technisch weitgehend fertig — 175 Spiele,
voller Lauf grün, gepusht —, offen sind vor allem Prüfungen mit Kindern, Lehrperson und echten Geräten. Danach ging die
Sitzung zu Patriks Fragen nach Besucherzahlen und freiwilligen Beiträgen: Entscheidvorlage zum Zählen der Aufrufe,
Rückmeldung auf GitHub für Erwachsene, Beiträge über Ko-fi, Patreon und GitHub Sponsors.

Patrik hat drei Commits gemacht (`a3c9bf7`, `36ac8eb`, `71fcef8`) und bis `71fcef8` gepusht. Entwickler-Bemerkungen:
keine offenen (54, alle erledigt).

## Entscheide (Patrik, 20.11.2026)
- **RM1 a:** Die Rückmeldung zeigt auf GitHub Discussions, nicht auf Issues; Issues bleiben die Arbeitsliste der
  Entwicklung. Patrik hat Discussions eingeschaltet.
- **KP1 a:** Ko-fi und Patreon behalten die Konten aus PruneCopy (`ko-fi.com/prunecopy`, `patreon.com/PruneCopy`); ihre
  Seiten nennen künftig die Person und beide Projekte. Patrik stellt die Texte um.
- **Sponsors ausblenden** bis zur Freigabe durch GitHub (Wunsch Patrik, keine Kennung).
- **BZ1** (Aufrufe zählen): Vorlage geschrieben, **offen**.

## Neu
- **`docs/entscheid_besucherzahlen.md`** — Vorlage BZ1: a Cloudflare vor eigener Domain (kein neuer Datenfluss aus
  dem Browser), b Zählpixel eines Dienstes ohne Cookies, c eigener Meldungsserver zählt. Befund beim Durchrechnen: eine
  neue Domain ist eine neue Herkunft — Profile und Protokolle im Browser kommen nicht mit; wer schon spielt, muss sichern
  und einlesen. Angaben zu Cloudflare und GoatCounter aus dem Wissen des Modells, als (NP) markiert.
- **Rückmeldung für Erwachsene** (`RUECKMELDUNG` in `portal/unterstuetzen.js`): „💬 Gefällt Ihnen Eulenpfad?“ mit Link
  auf Discussions, Hinweis „keine Namen von Kindern“ und „Fehler mit 🙋 Melden“. Sichtbar in Portal-Fusszeile,
  Anleitung für Erwachsene (eigener Abschnitt vor den häufigen Fragen) und Verwaltung → Einstellungen.
- **`.github/FUNDING.yml`** mit `ko_fi`, `patreon`; `github` auskommentiert bis zur Freigabe.
- **`docs/profiltexte_beitraege.md`** — Texte zum Kopieren für GitHub Sponsors (Bio, Einleitung, Stufen ohne
  Belohnung), Ko-fi, Patreon und die Begrüssung in Discussions, englisch und deutsch.

## Geändert
- `portal/unterstuetzen.js`: `kaffee` zeigt auf Ko-fi, neuer Eintrag `patreon`; `github` mit leerer `url`, Adresse im
  Kommentar.
- `tools/pruefe_spiele.js`: Die Prüfung der Beitragslinks meldet auch `RUECKMELDUNG` in Dateien des App-Ordners
  ausser Verwaltung und Anleitung für Erwachsene.
- `docs/anleitung_freiwillige_beitraege.md` Abschnitt 6: Stand Sponsors (eingereicht, wartet), was nach der Freigabe zu
  tun ist, Entscheid KP1 a.

## Stolperfallen
- **Ko-fi sperrt Abrufe** (HTTP 403, Cloudflare-Prüfung): Den Ko-fi-Link kann nur ein Mensch im Browser prüfen.
- **Port 8765 belegt:** Der Entwickler-Server `lernspiele` startete nicht (WinError 10013); `lernspiele-3` (8769) ging.
  Vermutlich lief dort schon ein eigener Server Patriks.
- **Verwaltung im Testbrowser:** Sie braucht eine angemeldete Aufsicht. Angelegt mit den Werten aus
  `tools/anleitung_bilder.js` auf einem zweiten, leeren Port (8767), danach den Speicher geleert — nicht auf 8765, wo
  Patriks lokale Daten liegen können.
- **Hook-Kandidat:** Ob die Links in `unterstuetzen.js` und `RUECKMELDUNG` erreichbar sind, wurde von Hand mit `curl`
  geprüft (Sponsors 302 auf das Profil, Discussions erst 404, dann 200). Ein Prüfschritt vor dem Push, der jede
  eingetragene `url` abruft und Weiterleitung auf ein Profil oder 404 meldet, hätte das abgenommen; Ko-fi bleibt dabei
  ausgenommen (403). Nur ein Fall bisher, darum nur notiert.

## Verifikation
- `node tools/pruefe_skripte.js`: „Keine Fehler.“ (nach jedem Schritt).
- `node tools/pruefe_spiele.js zehner-ergaenzer`: „Keine Fehler.“ — läuft die Prüfung der Beitragslinks mit.
- Im Browser: Portal-Fusszeile, Beitragsseite (Ko-fi, Patreon; Sponsors zuerst sichtbar, dann ausgeblendet), Anleitung
  für Erwachsene, Verwaltung → Einstellungen als Test-Aufsicht; keine Konsolenfehler.
- Links: Patreon 200, Discussions 200, Sponsors 302 auf das Profil (darum ausgeblendet), Ko-fi nicht abrufbar.
- Kein voller Eulenpfad-Lauf: geändert wurden nur Portal, Anleitung, ein Block der Verwaltung und eine Prüfung im
  Testskript; kein Spiel und kein Rahmen-Code.

## Offene Punkte / Plan für die nächste Session
1. **Sponsors einschalten** nach der E-Mail von GitHub: `url` in `portal/unterstuetzen.js` aus dem Kommentar,
   `#` vor `github:` in `.github/FUNDING.yml` entfernen, Link prüfen, pushen.
2. **Profiltexte** auf Ko-fi, Patreon, Sponsors und den Begrüssungsbeitrag in Discussions eintragen (Patrik,
   `docs/profiltexte_beitraege.md`).
3. **BZ1** entscheiden (Patrik); hängt an LERN-29 (Name und Domain).
4. Wünsche an den Rahmen aus LERN-55, zuerst „Hinweis nach einem Fehler kürzen“ (`bildhoehe_offen.md`).
5. Kleine Stufen mit Serien (Himmels-Forscher s1, Lebensraum s5); die übrigen 123 Spiele mit `--schritte` messen.
6. Sudokus freigeben (Patrik).
