# Textsortenatlas – Projektnotizen (Übergabe)

Nachschlagewerk zu den 7 Matura-Textsorten in Österreich (Deutsch, SRDP). Eine einzige, in sich geschlossene Datei: `index.html` (HTML + CSS + JS, keine Build-Schritte, keine externen Anfragen: Schriften seit 16.12.2026 eingebettet).

## Zweck dieses Zweigs (`homepage`)
Variante für die Einbindung in eine Homepage (statt Teams-Tab). Der Zweig `main` bleibt unverändert der Stand für Teams/GitHub Pages. Hier frei umbauen (z. B. Iframe-Einbindung, Header/Footer anpassen, Navigation, Zoom-Buttons entfernen).

## Stand und Veröffentlichung
- Repo: `schmidh2/Textsortenatlas`, live über GitHub Pages aus `main`: https://schmidh2.github.io/Textsortenatlas/
- GitHub-CLI (`gh`) ist auf diesem Mac angemeldet, `git push` funktioniert. Pushes auf `homepage` verändern die Live-Seite nicht.
- Beim Testen der Live-Seite Cache umgehen (`?v=2` an die URL), sonst sieht man oft alte Stände.
- Die Datei lässt sich lokal per `python3 -m http.server` testen.

## Aufbau von index.html
Datenobjekte im `<script>`: `OPERATOREN`/`NIVEAUS`, `KRITERIEN`, `VERGLEICH` (Vergleichsmatrix), `WORDBANK` u. a. (Sprachbaukasten), `STILMITTEL`/`QUIZ`/`ANALYSE`/`TEXTTRAINING` (Stilmittel und fünf Übungsformen), `TEXTSORTEN` (die 7 Karten), `TRAINING`/`QUELLEN` (Übungsaufträge, Musterlösungen mit Randnotizen, Selbstcheck, Quellenlinks). Die Seite wird per JS aus diesen Daten gerendert. Design: Tokens als CSS-Variablen (hell/dunkel), Schriften Fraunces, Public Sans, IBM Plex Mono, Caveat.

## Indirekte Rede, Zitieren, Zeitplan (seit 16.12.2026, auf `main` und `homepage`)
- Drei eigene Abschnitte nach „Stilmittel“, mit Reitern in der Kopfzeile: `#indirekt`, `#zitieren`, `#zeitplan`. Erklärteile stehen als HTML im Abschnitt, Übungen und Tabelle kommen aus Datenobjekten.
- Daten: `IR_VERBEN` (Konjugationstabelle; `ir` 1 = Konjunktiv I, 2 = Ersatzform; `alt` für Sonderanzeige), `IR_KONJ1`, `IR_ERSATZ`, `IR_VERSCHIEBUNG`, `IR_EINLEITUNG` (Lückensätze, `o` Optionen, `a` Lösung, `e` Erklärung), `IR_FEHLER` (Satzteile `t`, falscher Teil `f`, Korrektur `k`), `IR_UMWANDELN`, `IR_ZEITUNG`, `ZIT_EINBAUEN` (Eingabe mit Musterlösung `m` und Prüfpunkten `c`), `ZIT_BEILAGE` (Textbeilage mit Zeilen), `ZIT_RICHTIG` (erste Option ist die richtige, wird gemischt), `ZIT_ZEILE`, `ZIT_FORM`, `ZP_UMFANG`/`ZP_PHASEN` (Zeitplaner).
- Prüfpunkte bei Eingaben: `{w:"sei|seien"}` = eines dieser Wörter muss vorkommen, `{no:"ich|bin"}` = darf nicht vorkommen, `{re:"…"}` = regulärer Ausdruck. Bei „Umwandeln“ wird die Redeeinleitung bis zum ersten Komma/Doppelpunkt nicht geprüft. Neue Aufgaben immer mit der eigenen Musterlösung testen (alle Prüfpunkte müssen ✓ zeigen).
- Logik: `initIndirektZitieren` (gemeinsame Bausteine `makeChoice`, `makeInput`, `makeTabs`) und `initZeitplan`. Die Aufgabenzahlen im Text (`#irCount`, `#zitCount`) werden automatisch gesetzt.
- Alle Beispielsätze, die Zeitungstexte und die Textbeilage „Die Kunst des Wartens“ (Miriam Lechner) sind erfunden.

## Wichtige Erkenntnisse (nicht noch einmal einbauen)
- Kein `overflow-x:hidden` auf html/body (schneidet Inhalt ab). Raster mit `minmax(0,1fr)` bzw. `minmax(min(Xpx,100%),1fr)` bauen. `overflow-wrap:anywhere` nur auf `main`, nicht auf den Header (zerbricht das Logo).
- In Teams-Tabs (Iframe) wird die Breite manchmal erst nach einem Fenster-Resize korrekt gesetzt und Pinch-Zoom ist blockiert. Deshalb gibt es eigene Zoom-Buttons (`#zoomwrap` + `.zoom-controls`). Für eine Homepage-Einbindung eventuell entfernen.
- claude.ai-Artifacts lassen sich nicht in fremde Iframes einbetten (`X-Frame-Options: SAMEORIGIN`), GitHub Pages schon.

## Inhaltliche Regeln
- Keine Links auf Seiten, die Bücher oder Texte zu Textsorten verkaufen (Verlage, Shops, Amazon-Partnerlinks). Erlaubt: amtliche Quellen (matura.gv.at, bmb.gv.at) und nichtkommerzielle Seiten wie deutsche-grammatik.net.
- Angaben zu Umfang und Bewertungskriterien folgen dem amtlichen Textsortenkatalog (matura.gv.at). Klausur: eines von 3 Aufgabenpaketen, 2 Texte, 300 Minuten.
- Modelltexte sind eigene, erfundene Beispiele (Ausnahme: Eichendorff „Mondnacht“, gemeinfrei). Leserbrief und Kommentar haben Prüfungsumfang, die anderen fünf sind gekürzt und so gekennzeichnet.
- Umlaute in Dateinamen/URLs beachten (deutsche-grammatik.net nutzt `erörterung`, `übungen`).

## Zusätzlich
Es gibt eine Artifact-Kopie in claude.ai (nur Ansicht, nicht das Original): https://claude.ai/artifact/NqFxpprohFaaJddQSM5HR2

## Homepage-Variante veröffentlichen und mit main abgleichen
- Eigene Webadresse: https://schmidh2.github.io/Textsortenatlas-Homepage/ (Repo `schmidh2/Textsortenatlas-Homepage`, Remote `homepage-site`, Pages aus dessen `main`).
- Inhaltliche Änderungen kommen auf `main` (Teams-Version) und werden mit `./sync-homepage.sh` in `homepage` übernommen und veröffentlicht. Bei Konflikten bricht das Skript ab, ohne etwas zu verändern.
- Design (CSS, Kopfzeile) nur auf `homepage` ändern, Inhalte (Datenobjekte im Skript) nur auf `main`, dann gibt es kaum Konflikte.
- Auf `main` läuft zusätzlich die GitHub-Action `.github/workflows/sync-homepage.yml`: Jeder Push auf `main` führt `main` selbst in `homepage` zusammen und veröffentlicht die Homepage. Schlägt sie fehl (Konflikt), von Hand zusammenführen. Wer `homepage` lokal schon zusammengeführt hat, holt nach dem Push auf `main` zuerst `origin/homepage` (`git pull --no-rebase origin homepage`) und ruft erst dann `./sync-homepage.sh` auf.

## Pflichtpunkte Datenschutz und Barrierefreiheit (seit 16.12.2026, auf `main` und `homepage`)
- Schriften als `data:`-URLs eingebettet (main: Fraunces, Public Sans, IBM Plex Mono, Caveat; homepage: Fira Sans, Ubuntu, Caveat), keine Anfrage an Google Fonts.
- Kontrast: homepage `--accent` `#0072AE` (vorher `#009FE3`), `--ink-faint` `#6B6B6B`, Reiter mit dunkler Schrift auf hellen Tönen; main `--ink-faint` `#5F6672` (hell) und `#8A93A1` (dunkel).
- Quiz-Rückmeldung mit ✓/✗, Sprunglink „Zum Inhalt springen“ (`main#inhalt`).
- Im Fußtext ein aufklappbarer Abschnitt „Datenschutz und Offenlegung“ (`#datenschutz`). Offenlegung: Mag. Harald Schmidt, Pressbaum (am 16.12.2026 bestätigt).
- Diese Änderungen betreffen auf beiden Zweigen dieselben Stellen (Kopf des `<style>`, Fußtext). Beim nächsten `./sync-homepage.sh` kann es deshalb einen Konflikt geben: dann von Hand zusammenführen, auf `homepage` die eigenen Schriften und Farben behalten.
- Seit 20.12.2026 stehen die vollständigen Schriftlizenzen aufklappbar in `#datenschutz` (`details.lizenz`). Die Schriften sind je Zweig verschieden (main: Fraunces, Public Sans, IBM Plex Mono, Caveat; homepage: Fira Sans, Ubuntu, Caveat), dieser Block also auch.
