# Fachliche & Visuelle Spezifikation (SPEC) – Projekt-Kosmos

**Status:** v0.5 (umgesetzt) | **Live-URL:** `https://nonoma66-byte.github.io/`

---

## 1. Zielsetzung
Der **Projekt-Kosmos** präsentiert die offene Werkzeugfamilie (*SchreibmaschinePY*, *Kochmaschine*, *TaxoLang*, *TaxoLang-Editor*, *Screenmaschine*) als ruhige, lebendige Evolutionskarte im Sternenhimmel. Er nutzt **TaxoLang** produktiv als Datenquelle und dient zugleich als **Phase-1-Prototyp** für die HTML5-Bühnen-Engine der **Screenmaschine**.

---

## 2. Datenmodell (`kosmos/.profile.toml` & `kosmos/*.taxo`)
* **Knoten-Typen (`kind`):** `app`, `cli`, `format`, `library`, `concept` (Protostern), `cluster`, `about` (Polarstern), `constellation` (Sternbild Gemini ♊), `galaxy` (entfernte Sprach-Galaxie), `tool` (externes Werkzeug als Orbit-Mond oder geteilter Begleit-Satellit), `black_hole` (Schwarzes Loch TON 618 für Datenschutz), `comet` (Easter-Egg-Komet 66-B).
* **Pflichtfelder:** `kind`, `lang`, `status` (`aktiv`, `prototyp`, `idee`, `archiviert`).
* **Optionale Felder:** `parent`, `parents`, `title`, `subtitle`, `repo`, `homepage`, `license`, `year`, `weight` (1–5), `coords` (`{ x, y }`), `media`, `avatar` (lokaler Bildpfad, z. B. `./assets/avatar.webp`).
* **Merkmale (`#`):** z. B. `#Sprache{Rust}`, `#Stack{PySide6}`, `#Plattform{Desktop}`, `#Meilenstein{v0.1.1}`, `#Prinzip{Spec-Driven}` – steuern Sternfarbe und Badges im Info-Panel.
* **Gerichtete Verbindungen (`&`):**
  * `&BautAuf{...}` – Direkte Weiterentwicklung
  * `&InspiriertVon{...}` – Ideen-Ursprung
  * `&LiefertDaten{...}` – Technischer Datenfluss
  * `&Nutzt{...}` – Technische Abhängigkeit (auch von Projekten zu externen Werkzeugen `kind: tool`)
  * `&Begleitet{...}` – Gemeinsame Entwicklung (Sternbild Gemini ♊ → Projekte)
  * `&Speist{...}` – Entfernte Sprach-Galaxie (`kind: galaxy`) speist Projekt mit Sternenstaub
* **Lebendige Roadmap (`kosmos/Roadmap.taxo.list`, TaxoLang `v0.2.0`-Nebenformat):**
  * Pflegt laufende Arbeitspakete, offene Ideen (`[ ]`) und erreichte Meilensteine (`[x]`) projektübergreifend als menschenlesbare Klartext-Checkliste.
  * Verweist über `@Projekt`-Sigils direkt auf die Stammdateien (`kosmos/*.taxo`), trägt optionale Merkmale (`#`) und eingerückte Notizen (`  > ...`).
  * Wird durch `taxo check kosmos/ --strict` automatisch mit auf gültige Syntax und intakte `@`/`&`-Verweise geprüft.

---

## 3. Visuelles Konzept & Atmosphäre

### 3.1 Nachthimmel & Kosmischer Nebel
* **Tiefe & Nebel:** Tiefdunkler Nachthimmel mit funkelnden Hintergrundsternen und **deutlich wahrnehmbarem, vielschichtigem kosmischem Nebel** (weiche, mehrlagige Farb-Wolken in Tiefblau, Indigo, Violett und zartem Cyan/Bernstein).
* **Leitsterne (Aktive Projekte):** Gefärbt nach `#Sprache{...}` (Rust = Warmorange, Python = Blau, HTML/JS = Gold, Sonstige = Silberweiß), Größe nach `weight`.
* **Protosterne (`status: idee`):** Kleiner, sanft pulsierend mit gestricheltem Lichthof (z. B. *Screenmaschine*).
* **Polarstern (`kind: about`):** Ruhiger Orientierungspunkt „Über mich“ mit feinem Vierstrahl-Funkeln (zusätzlich über Button oben links erreichbar).
* **Sternbild Gemini (♊):** Zeigt **Castor & Pollux** (Mensch & KI) mit charakteristischen Sternbild-Linien und hauchzarten `&Begleitet`-Verbindungen zu gemeinsam entwickelten Projekten.
* **Entfernte Sprach-Galaxien (`kind: galaxy`):** Verwendete Programmiersprachen (*Python*, *Rust*, *HTML/JS*) erscheinen als sanft schimmernde, leicht gekippte Spiralgalaxien in größerer Tiefe (eigene Tiefen-Parallaxe) am Rand des Kosmos. Aus ihnen strömt **sanfter Sternenstaub** entlang geschwungener Bahnen (`&Speist`) hin zu den jeweiligen Projekten.
* **Externe Werkzeuge im Hybrid-Modell (`kind: tool`):** Externe Tools und Ökosystem-Bausteine (*Pandoc*, *Ghostscript*, *Cooklang*, *Typst*, *PySide6*, *PyO3*) sind vollwertige `.taxo`-Knoten und ordnen sich automatisch anhand ihrer `&Nutzt`-Verbindungen an:
  * **Orbit-Monde (genutzt von genau 1 Projekt):** Kreisen langsam und ruhig auf feinen elliptischen Umlaufbahnen direkt um ihr Projekt (z. B. *Pandoc* & *Ghostscript* um *SchreibmaschinePY*, *Cooklang* um *Kochmaschine*). Ihre Namen bleiben im Ruhezustand dezent und blenden bei Hover, Auswahl oder näherem Zoom klar ein.
  * **Geteilte Begleit-Satelliten (genutzt von ≥ 2 Projekten):** Schweben als kleine, kristalline Satelliten zwischen den beteiligten Projekten (z. B. *PySide6*, *Typst*, *PyO3*) mit hauchzarten gepunkteten Verbindungen, die bei Fokus aufleuchten.
* **TON 618 – Das Schwarze Loch (`kind: black_hole`, Datenschutz):** Schwebt ruhig in der unteren linken Ecke des Kosmos mit ausreichend Abstand zum Rand und zur Legende. Tiefschwarzer Kern (Ereignishorizont), leicht geneigte, sanft rotierende Akkretionsscheibe in warmem Gold/Bernstein (`THEME.blackHole`) und dezenter Gravitationslinsen-Halo. Hintergrundstaub im Einflussradius wird sanft spiralförmig nach innen gezogen, leuchtet beim Eintritt in die Akkretionsscheibe kurz auf, fadet am Ereignishorizont weich aus und erscheint am Rand des Kosmos neu.
* **Komet 66-B (`kind: comet`, Easter Egg):** Zieht sehr gemächlich weite, sanfte Kurven durch den Kosmos mit leuchtendem Kometenkern und weichem Schweif entgegen der Flugrichtung, pausiert kurz außerhalb des sichtbaren Bereichs und startet eine neue Bahn. Bei Maus-Annäherung bremst der Komet sanft ab (Hover-Bremse), damit er entspannt angeklickt werden kann. Beim Klick zeigt das Detailpanel das lokale Avatar-Bild (`./assets/avatar.webp`), den festen Einleitungstext, genau eine zufällige `>`-Notiz aus `Kosmische Fundstücke` (ohne direkte Wiederholung, inkl. Sammler-Zähler `Akte X / 11`) sowie eine zufällige, kursive Spurensicherungs-Fußzeile (ohne „Nächster Spruch“-Button – für ein neues Fundstück muss der Komet erneut eingefangen werden).

### 3.2 Sanfte Bewegung & Lebendigkeit
* **Organisches Schweben:** Leitsterne, Hintergrundsterne (mit leichter Parallaxe) und kosmische Nebelschwaden bewegen sich kontinuierlich sehr sanft und beruhigend (langsames Atmen/Driften, keine hektischen Effekte).
* **Gerichtete Evolutions-Linien:** Feine Kanten verbinden die Knoten; ruhige Lichtimpulse wandern in Richtung `from → to`.
* **Barrierefreiheit:** Bei gesetztem Systemwunsch `prefers-reduced-motion: reduce` werden Eigenbewegung und Nebel-Drift automatisch auf ein Minimum reduziert.

---

## 4. Interaktion (Maus & Touch)

### 4.1 Kamera-Steuerung (Pan & Zoom)
* **Maus:**
  * Ziehen (Drag) auf dem Hintergrund verschiebt den gesamten Sternenhimmel samt sanftem Nachgleiten (Inertia/Dämpfung).
  * Mausrad zoomt ruhig um die Mausposition hinein/heraus (mit sinnvollen Min-/Max-Grenzen).
* **Touch (Smartphone & Tablet):**
  * Ziehen mit einem Finger verschiebt den Ausschnitt (Panning).
  * Zwei-Finger-Geste (Pinch-to-Zoom) zoomt stufenlos.
* **Klick vs. Ziehen:** Kurzes Antippen/Klicken öffnet das Info-Panel eines Sterns; erst ab einem kleinen Bewegungsschwellwert wird die Geste als Kamera-Bewegung gewertet.
* **Reset:** Ein dezenter Button (z. B. „Ansicht zurücksetzen“ / Taste `0` oder `R`) führt die Kamera weich in die Standard-Übersicht zurück.

### 4.2 Panels, Roadmap, Lizenz & Impressum
* **Hover:** Stern oder Verbindungslinie hebt sich ruhig hervor und zeigt einen kompakten Tooltip.
* **Info-Panel (Glassmorphism):** Klick auf einen Stern öffnet das halbtransparente Panel mit Beschreibung, Notizen (`>`), Merkmal-Badges (`#`), GitHub-Link, klickbaren Nachbar-Sternen und – sofern vorhanden – den zugeordneten **Roadmap-Punkten** aus `kosmos/Roadmap.taxo.list` (automatisch über `@`-Verweise verknüpft).
* **Lebendige Roadmap (Overlay/Panel):** Ein dezenter Button **„Roadmap“** in der HUD-Leiste oben links (sowie Taste `L`) öffnet das ruhige Glassmorphism-Roadmap-Panel mit:
  * Fortschrittsanzeige (`erledigt / gesamt`) und kompakten Filtern (**Alle**, **Offen**, **Erledigt**),
  * klar gegliederten Abschnitten aus `kosmos/Roadmap.taxo.list` inkl. Checkbox-Status, Merkmal-Tags und Notizen,
  * klickbaren `@Projekt`-Verweisen, die direkt zum jeweiligen Stern schwenken und dessen Info-Panel öffnen.
* **MIT-Lizenz, Datenschutz & Impressum:** Ganz unten rechts stehen dezent und jederzeit erreichbar der **MIT-Lizenz-Hinweis** (verlinkt auf `LICENSE`), der **Datenschutz**-Button (öffnet direkt das TON-618-Detailpanel aus `kosmos/TON_618.taxo` – 1-Klick-Zugang & Barrierefreiheit) sowie das **Impressum** (öffnet ein schlichtes Overlay).

---

## 5. Theme-Entkopplung
Sämtliche visuellen und Bewegungs-Parameter (Nebel-Layer, Parallaxe, Drift-Amplitude, Farben, Linien-Optik) liegen gebündelt im `THEME`-Objekt und in `--sm-*`-CSS-Variablen, damit sie direkt in die **Screenmaschine** übernommen werden können.
