# Aufgabe: Interaktive Lernapp aus einem Studienheft

## Deine Aufgabe
Baue aus dem beigelegten Skript (`Skript.pdf` im Projektordner) eine vollständige, interaktive Weblernapp. Sie muss den **gesamten Inhalt des Hefts von der ersten bis zur letzten Lektion inhaltlich vollständig abdecken** – nicht zusammengefasst, sondern wirklich durchgearbeitet, Schritt für Schritt, Unterkapitel für Unterkapitel.

Das Fach ist beliebig (mathematisch oder nicht). Erkenne das Thema selbst aus dem Heft und wähle passende Darstellungs- und Interaktionsformen.

**Deliverable:** Eine einzige Datei `index.html` – kein Backend, kein Build-Schritt, per Doppelklick im Browser lauffähig und unverändert auf GitHub Pages hostbar.

---

## Phase 0 — Heft vollständig lesen (bevor du eine Zeile Code schreibst)

1. Extrahiere den Text der PDF (pdftotext / pypdf / PyMuPDF).
2. **Rendere alle Seiten zusätzlich als Bilder** – Textextraktion verstümmelt Formeln, Tabellen und Sonderlayout fast immer. Die Seitenbilder sind bei Formeln, Tabellen, Grafiken und exakten Zahlen maßgeblich. Achte auf den Offset zwischen gedruckter und physischer Seitenzahl.
3. Erstelle eine Strukturkarte: Lektionen → Unterkapitel. Notiere pro Unterkapitel: Kernkonzepte, Definitionen, Formeln (falls vorhanden), Beispiele, Datensätze, prägnante Zitate.
4. **Erst dann** plane die App-Architektur.

---

## Phase 1 — Fundament: Shell & Modul-Vertrag

Baue eine stabile Single-File-SPA:
- Sidebar-Navigation mit aufklappbaren Unterkapiteln und Fortschrittsanzeige je Lektion
- Hash-Router, sichtbarer Gesamtfortschrittsbalken
- Daten-getriebener Renderer mit wiederverwendbaren Blöcken: Absatz, Überschrift, Definitions-Box, Beispiel-Box, „Warum brauche ich das?"-Box, Aha-Box, Zitat, Tabelle, Formel-Block, Widget-Mountpunkt
- Quiz-Engine, Glossar-/Referenzseite, `localStorage`-Fortschritt
- Hilfsbibliothek passend zum Fach (MINT: Statistik-/Rechen-Helfer + Canvas-Plotter; sonst entsprechende Helfer)
- **Klarer Lektion-Modul-Vertrag** (Datenformat + Widget-API), damit jede Lektion unabhängig gebaut und am Ende in eine Datei integriert werden kann

---

## Phase 2 — Inhalt & Interaktion je Lektion

Arbeite Unterkapitel für Unterkapitel durch. Jedes Unterkapitel enthält:
- Kernaussage in eigenen Worten (kurze Absätze, gute Überschriften)
- Wichtigste Definitionen hervorgehoben (mit Heft-Bezug)
- Formeln sauber gesetzt (MathJax) – wo das Fach welche hat
- Das Beispiel/den Fall aus dem Heft nachgespielt (echte Zahlen/Inhalte aus der Quelle)
- Mindestens einen **Aha-Moment** (Analogie, Witz, Alltagsbezug)
- Eine **„Warum brauche ich das?"-Box**
- Ein Originalton-Zitat aus dem Heft wenn passend
- **Mindestens ein interaktives Element**, das das Konzept erfahrbar macht:
  - *MINT:* Live-Rechner, interaktive Plots, Schieberegler-Simulationen, Daten-Explorer, Schritt-für-Schritt-Wizard
  - *Nicht-mathematisch:* Drag&Drop-Zuordnung, Sortieraufgaben, Karteikarten, Lückentext, Matching, Zeitleiste, Prozess-Stepper, Entscheidungsbaum, Klick-Hotspots, Szenario-Entscheidung mit Feedback, Vorher-Nachher-Slider, klickbare Vergleichstabellen

---

## Phase 3 — Quiz, Glossar, Fortschritt

- Quiz am Ende jeder Lektion: ≥ 5 Multiple-Choice-Fragen mit sofortigem Feedback und Erklärung, Bestehensgrenze 80 %
- Glossar-/Formelsammlung-/Referenzseite (anklickbare Begriffe mit Erklärung; bei MINT zusätzlich alle Formeln + relevante Tabellen)
- Lernfortschritt (erledigte Kapitel, Quiz-Scores) in `localStorage`

---

## Phase 4 — Qualitätssicherung (nicht überspringen)

- **Korrektheit zuerst:** Prüfe Inhalte, Formeln, Beispielzahlen und Zitate gegen die Original-Seitenbilder. Pro Lektion eine kritische Prüfung auf Vollständigkeit, Korrektheit und funktionierende Interaktion – und behebe die Funde.
- **Automatischer Browser-Test:** Lade `index.html` headless (z. B. Puppeteer + System-Chrome/Edge) und prüfe: alle Seiten, Quizze und Widgets rendern fehlerfrei, keine Konsolenfehler, keine fehlgeschlagenen CDN-Requests, kein horizontaler Overflow auf dem Handy.
- **Visuelle Stichproben** per Screenshot der komplexesten Widgets.
- Iteriere, bis alles sauber ist.

---

## Technische Vorgaben

- **Exakt eine Datei `index.html`.** Alle Styles/Skripte inline oder per CDN. Keine Build-Pipeline.
- Kein Backend, kein Server; Persistenz nur über `localStorage`.
- CDNs nach Bedarf: MathJax (nur bei Formeln), Chart.js/D3 (bei Daten/Diagrammen), sonst nativ Canvas/SVG. Abhängigkeiten schlank halten.

---

## Design

Einladendes, klares Theme (hell oder dunkel – passend zum Fach), gute lesbare Typografie, **mobile-first**, animierte Übergänge beim Kapitelwechsel, sichtbarer Fortschrittsbalken.

Schreibe für jemanden, der den Stoff lernen *muss*, aber eigentlich nicht *will* – brich Trockenheit mit Kontext und Humor auf, bleib aber fachlich exakt. Sprache = Sprache des Hefts.

---

## Git & Deployment

- `git init`; committe nach logischen Meilensteinen (Setup → je Lektion → Build/Polish)
- `.gitignore`: das urheberrechtlich geschützte Quell-PDF und alle Rohextrakte **nicht** committen
- Auf Wunsch: zu GitHub pushen, GitHub Pages aktivieren und die Live-URL im Browser verifizieren (HTTP 200, keine Fehler)

---

## Parallelisierung (empfohlen)

Nutze parallele Subagenten/Workflows wenn möglich. Pipeline pro Lektion: **Recherche** (Text + Seitenbilder → vollständige Inhalts-Spezifikation) → **Autor** (Lektion-Modul gemäß Vertrag schreiben) → **kritische Verifikation** (gegen die Quelle) → **Fix**. So bleiben Lektionen unabhängig, integrierbar und die Qualität ist höher als in einem einzigen Durchgang.

---

## Autonomie

Du entscheidest alles selbst – Design, Farben, Formulierungen, Reihenfolge, Art der interaktiven Elemente. Frag nicht nach Detailentscheidungen.

Wenn du ganz am Anfang eine grundsätzliche Richtungsfrage hast, stelle sie **einmalig gebündelt** (z. B.: Theme hell/dunkel? Soll ich am Ende zu GitHub deployen – unter welcher Repo-URL?). Danach: autonom durcharbeiten bis alles fertig ist.

**Qualität über Speed. Vollständigkeit über Kürze.** Lieber ein wirklich gut gemachtes interaktives Element als fünf halbgare – aber jedes Unterkapitel braucht eines.

---

## Checkliste Endergebnis

Die fertige `index.html` …
- läuft per `open index.html` und auf GitHub Pages vollständig (kein Backend, Assets via CDN)
- deckt den **gesamten Heftinhalt** inhaltlich ab
- hat pro Unterkapitel **mindestens ein interaktives Lernelement**
- bietet Quiz, Glossar/Referenz und `localStorage`-Fortschritt
- ist auf dem Handy gut bedienbar
- ist eine eigenständige, vollwertige Lernapp – kein Skelett, keine Platzhalter

Los geht's.
