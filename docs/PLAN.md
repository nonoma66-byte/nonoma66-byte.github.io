# Technischer Architektur-Plan (PLAN) – Projekt-Kosmos

*Dieses Dokument beschreibt die technische Umsetzung der Spezifikation.*

## 1. Repository-Struktur

```text
nonoma66-byte.github.io/
├── CONSTITUTION.md                 # Unverrückbare Grundprinzipien
├── GEMINI.md                       # Projektkontext & Arbeitsregeln
├── LICENSE                         # MIT-Lizenz
├── README.md                       # Einstieg & lokaler Aufruf
├── docs/
│   ├── SPEC.md                     # Fachliche & visuelle Spezifikation
│   ├── PLAN.md                     # Technische Architektur
│   └── TASKS.md                    # Arbeitspakete in kleinen Schnitten
├── .github/
│   └── workflows/
│       └── build-kosmos.yml        # Lädt taxo v0.2.0 (+ SHA-256), prüft, baut JSONs & deployt Pages
├── assets/
│   └── avatar.webp                 # Lokales Avatar-Bild für Komet 66-B (ohne externe Requests)
├── kosmos/
│   ├── .profile.toml               # TaxoLang-Profil "kosmos"
│   ├── *.taxo                      # Einzelne Knoten (Projekte, Polarstern, Gemini)
│   └── Roadmap.taxo.list           # Lebendige Roadmap (TaxoLang v0.2.0 Nebenformat)
├── data/
│   ├── kosmos.json                 # Generiertes Sammlungs-JSON (auch lokal nutzbar)
│   └── roadmap.json                # Generiertes Roadmap-JSON aus Roadmap.taxo.list
└── index.html                      # Eigenständige HTML5-Canvas-Engine (inkl. THEME)
```

## 2. Build- & Deployment-Pipeline
1. **Quelle:** `kosmos/*.taxo`, `kosmos/Roadmap.taxo.list` + `kosmos/.profile.toml`.
2. **Automatisierung (`build-kosmos.yml`):**
   - Lädt das statische Linux-Binary von TaxoLang (`v0.2.0`, `x86_64-unknown-linux-musl.tar.gz`) und prüft dessen Integrität gegen `SHA256SUMS.txt`.
   - Führt `taxo check kosmos/ --strict` aus (prüft sowohl alle `.taxo`-Knoten als auch `.taxo.list`-Verweise und bricht bei Fehlern oder Warnungen ab).
   - Exportiert `taxo parse kosmos/ > _site/data/kosmos.json` und `taxo parse kosmos/Roadmap.taxo.list --format json > _site/data/roadmap.json`.
   - Kopiert `index.html`, `assets/` und `kosmos/`-Medien nach `_site/` und veröffentlicht via `actions/deploy-pages@v4`.
3. **Lokal:** `python -m http.server 8000` erlaubt direktes Testen mit `fetch('./data/kosmos.json')` und `fetch('./data/roadmap.json')`.

## 3. Canvas- & Kamera-Architektur (`index.html`)

### 3.1 Koordinaten-Modell (für Phase 2: Maus & Touch)
- **Weltkoordinaten (`world`):** Basispositionen der Sterne aus `meta.coords` (`0..1`), projiziert auf eine Referenz-Bühne, plus sanfter zeitabhängiger Drift-Offset (`dx(t)`, `dy(t)`).
- **Kamera-Zustand (`camera`):** `{ x, y, zoom, targetX, targetY, targetZoom }` mit sanfter Interpolation (Lerp) für flüssiges Nachgleiten und weiche Reset-Fahrten.
- **Umrechnung:**
  - `worldToScreen(wx, wy)` für das Rendern von Sternen, Kanten, Tooltips und Trefferzonen.
  - `screenToWorld(sx, sy)` für präzises Hit-Testing (`hitTest`) und Mausrad-/Pinch-Zoom um den Fokus-Punkt.
- **Eingabe über Pointer Events:** Einheitliche Behandlung von Maus und Touch über `pointerdown`, `pointermove`, `pointerup`, `pointercancel` (mit aktiver Pointer-Map für Zwei-Finger-Pinch-Zoom) plus `wheel` (`touch-action: none` auf dem Canvas).

### 3.2 Mehrschichtiger Kosmischer Nebel
- Mehrere weiche Nebel-Ebenen (Hintergrund-Farbwolken + feinere, langsam wandernde Nebelschwaden) konfiguriert über `THEME.background.nebulae`.
- Leicht unterschiedliche Parallaxe-Faktoren (`parallax: 0.12–0.24` für Tiefen-Nebel, `0.18–0.38` für Hintergrundsterne, `0.62` für entfernte Sprach-Galaxien, `1.0` für Projekt-Sterne und Werkzeug-Monde/-Satelliten) erzeugen beim Bewegen mit Maus/Finger ein räumliches Gefühl.
- **Galaxien, Sternenstaub & Hybrid-Tools (`THEME.galaxies`, `THEME.stardust`, `THEME.tools`):**
  - Entfernte Sprach-Galaxien (`kind: galaxy`) werden als gekippte, sanft rotierende Spiralgalaxien gerendert; `&Speist`-Kanten zeichnen statt harter Linien sanft geschwungene Bézier-Sternenstaub-Ströme aus der Galaxie zum Projekt.
  - Externe Werkzeuge (`kind: tool`) ermitteln ihren Darstellungsmodus dynamisch aus dem Graphen: Genau eine eingehende `&Nutzt`-Beziehung ergibt einen langsam kreisenden Orbit-Mond um das Host-Projekt; mehrere eingehende `&Nutzt`-Beziehungen ergeben einen geteilten kristallinen Begleit-Satelliten.
- **Schwarzes Loch TON 618 & Komet 66-B (`THEME.blackHole`, `THEME.comet`):**
  - `kind: black_hole` rendert Ereignishorizont, geneigte Akkretionsscheibe (hinterer & vorderer Bogen) sowie Gravitationslinsen-Halo und übt einen ruhigen Spiral-Sog auf lokale Staubpartikel aus.
  - `kind: comet` fliegt auf weiten quadratischen Bézier-Kurven mit Partikel-/Gradient-Schweif, sanfter Hover-Bremse und speziellem Detailpanel (lokaler Avatar, zufälliges Fundstück ohne direkte Wiederholung, Sammler-Zähler, Spurensicherungs-Fußzeile).

### 3.3 Brücke zur Screenmaschine & Nebenformat-Datenfluss
- `THEME` und die Kamera-Logik bleiben generisch (Knoten, Kanten, Kamera, Panels), sodass sie später direkt als Basis für `Screenmaschine/player/` übernommen werden können.
- `index.html` lädt `data/kosmos.json` und `data/roadmap.json` parallel (graceful fallback, falls `roadmap.json` offline fehlt) und verknüpft Roadmap-Posten dynamisch über die normalisierten `@`-Ziel-IDs (`entity_ref`) mit den jeweiligen Sternen im Kosmos.
