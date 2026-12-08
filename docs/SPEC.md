# Fachliche & Visuelle Spezifikation (SPEC) – Projekt-Kosmos

**Status:** v0.2 (umgesetzt) | **Live-URL:** `https://nonoma66-byte.github.io/`

---

## 1. Zielsetzung
Der **Projekt-Kosmos** präsentiert die offene Werkzeugfamilie (*SchreibmaschinePY*, *Kochmaschine*, *TaxoLang*, *TaxoLang-Editor*, *Screenmaschine*) als ruhige, lebendige Evolutionskarte im Sternenhimmel. Er nutzt **TaxoLang** produktiv als Datenquelle und dient zugleich als **Phase-1-Prototyp** für die HTML5-Bühnen-Engine der **Screenmaschine**.

---

## 2. Datenmodell (`kosmos/.profile.toml` & `kosmos/*.taxo`)
* **Knoten-Typen (`kind`):** `app`, `cli`, `format`, `library`, `concept` (Protostern), `cluster`, `about` (Polarstern), `constellation` (Sternbild Gemini ♊).
* **Pflichtfelder:** `kind`, `lang`, `status` (`aktiv`, `prototyp`, `idee`, `archiviert`).
* **Optionale Felder:** `parent`, `parents`, `title`, `subtitle`, `repo`, `homepage`, `license`, `year`, `weight` (1–5), `coords` (`{ x, y }`), `media`.
* **Merkmale (`#`):** z. B. `#Sprache{Rust}`, `#Stack{PySide6}`, `#Plattform{Desktop}`, `#Meilenstein{v0.1.1}`, `#Prinzip{Spec-Driven}` – steuern Sternfarbe und Badges im Info-Panel.
* **Gerichtete Verbindungen (`&`):**
  * `&BautAuf{...}` – Direkte Weiterentwicklung
  * `&InspiriertVon{...}` – Ideen-Ursprung
  * `&LiefertDaten{...}` – Technischer Datenfluss
  * `&Nutzt{...}` – Technische Abhängigkeit
  * `&Begleitet{...}` – Gemeinsame Entwicklung (Sternbild Gemini ♊ → Projekte)

---

## 3. Visuelles Konzept & Atmosphäre

### 3.1 Nachthimmel & Kosmischer Nebel
* **Tiefe & Nebel:** Tiefdunkler Nachthimmel mit funkelnden Hintergrundsternen und **deutlich wahrnehmbarem, vielschichtigem kosmischem Nebel** (weiche, mehrlagige Farb-Wolken in Tiefblau, Indigo, Violett und zartem Cyan/Bernstein).
* **Leitsterne (Aktive Projekte):** Gefärbt nach `#Sprache{...}` (Rust = Warmorange, Python = Blau, HTML/JS = Gold, Sonstige = Silberweiß), Größe nach `weight`.
* **Protosterne (`status: idee`):** Kleiner, sanft pulsierend mit gestricheltem Lichthof (z. B. *Screenmaschine*).
* **Polarstern (`kind: about`):** Ruhiger Orientierungspunkt „Über mich“ mit feinem Vierstrahl-Funkeln (zusätzlich über Button oben links erreichbar).
* **Sternbild Gemini (♊):** Zeigt **Castor & Pollux** (Mensch & KI) mit charakteristischen Sternbild-Linien und hauchzarten `&Begleitet`-Verbindungen zu gemeinsam entwickelten Projekten.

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

### 4.2 Panels, Lizenz & Impressum
* **Hover:** Stern oder Verbindungslinie hebt sich ruhig hervor und zeigt einen kompakten Tooltip.
* **Info-Panel (Glassmorphism):** Klick auf einen Stern öffnet das halbtransparente Panel mit Beschreibung, Notizen (`>`), Merkmal-Badges (`#`), GitHub-Link und klickbaren Nachbar-Sternen.
* **MIT-Lizenz & Impressum:** Ganz unten rechts stehen dezent und jederzeit erreichbar sowohl der **MIT-Lizenz-Hinweis** (verlinkt auf `LICENSE`) als auch das **Impressum** (öffnet ein schlichtes Overlay).

---

## 5. Theme-Entkopplung
Sämtliche visuellen und Bewegungs-Parameter (Nebel-Layer, Parallaxe, Drift-Amplitude, Farben, Linien-Optik) liegen gebündelt im `THEME`-Objekt und in `--sm-*`-CSS-Variablen, damit sie direkt in die **Screenmaschine** übernommen werden können.
