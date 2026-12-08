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
│       └── build-kosmos.yml        # Lädt taxo v0.1.1, prüft, baut kosmos.json & deployt Pages
├── kosmos/
│   ├── .profile.toml               # TaxoLang-Profil "kosmos"
│   └── *.taxo                      # Einzelne Knoten (Projekte, Polarstern, Gemini)
├── data/
│   └── kosmos.json                 # Generiertes Sammlungs-JSON (auch lokal nutzbar)
└── index.html                      # Eigenständige HTML5-Canvas-Engine (inkl. THEME)
```

## 2. Build- & Deployment-Pipeline
1. **Quelle:** `kosmos/*.taxo` + `kosmos/.profile.toml`.
2. **Automatisierung (`build-kosmos.yml`):**
   - Lädt das statische Linux-Binary von TaxoLang (`v0.1.1`, `x86_64-unknown-linux-musl.tar.gz`).
   - Führt `taxo check kosmos/ --strict` aus (bricht bei Fehlern oder Warnungen ab).
   - Exportiert `taxo parse kosmos/ > _site/data/kosmos.json`.
   - Kopiert `index.html` und `kosmos/`-Medien nach `_site/` und veröffentlicht via `actions/deploy-pages@v4`.
3. **Lokal:** `python -m http.server 8000` erlaubt direktes Testen mit `fetch('./data/kosmos.json')`.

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
- Leicht unterschiedliche Parallaxe-Faktoren (`parallax: 0.15` für Tiefen-Nebel, `0.35` für Hintergrundsterne, `1.0` für Projekt-Sterne) erzeugen beim Bewegen mit Maus/Finger ein räumliches Gefühl.

### 3.3 Brücke zur Screenmaschine
- `THEME` und die Kamera-Logik bleiben generisch (Knoten, Kanten, Kamera, Panels), sodass sie später direkt als Basis für `Screenmaschine/player/` übernommen werden können.
