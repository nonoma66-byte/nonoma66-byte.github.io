# Roadmap & Arbeitspakete (TASKS) – Projekt-Kosmos

Jeder Task ist ein kleiner, eigenständig im Browser testbarer vertikaler Schnitt.

## Phase 1: Fundament & erster Live-Deploy (erledigt)
- [x] **T1.1:** Repository `nonoma66-byte.github.io` anlegen, `kosmos/.profile.toml` und alle 7 `.taxo`-Knoten erstellen (`SchreibmaschinePY`, `Kochmaschine`, `TaxoLang`, `TaxoLang_Editor`, `Screenmaschine`, `Ueber_mich`, `Gemini`).
- [x] **T1.2:** Mit `taxo check kosmos/ --strict` validieren und `data/kosmos.json` per `taxo parse kosmos/` erzeugen.
- [x] **T1.3:** Erste interaktive `index.html` mit entkoppeltem `THEME`-Objekt, Leitsternen, Protostern, Evolutions-Lichtimpulsen, Polarstern, Sternbild Gemini (♊), Glassmorphism-Panel und Impressum bauen.
- [x] **T1.4:** GitHub-Actions-Workflow `.github/workflows/build-kosmos.yml` (mit statischem `taxo v0.1.1`-Linux-Binary) einrichten und `https://nonoma66-byte.github.io/` live schalten.
- [x] **T1.5:** Projekt-Dokumentation (`CONSTITUTION.md`, `GEMINI.md`, `docs/SPEC.md`, `docs/PLAN.md`, `docs/TASKS.md`) anlegen.

## Phase 2: Atmosphäre, Bewegung, Steuerung & Lizenz-Feinschliff (erledigt)
- [x] **T2.1:** **Kosmischer Nebel ausbauen** – mehrschichtige, deutlich sichtbare aber ruhige kosmische Nebelwolken und feine Farb-Übergänge sauber über `THEME.background.nebulae` konfigurierbar machen.
- [x] **T2.2:** **Sanfte Eigenbewegung** – organisches, langsames Schweben/Atmen der Sterne, sanfte Nebel-Drift und dezente Tiefen-Parallaxe einbauen (inkl. Respekt vor `prefers-reduced-motion`).
- [x] **T2.3:** **Maus- & Touch-Navigation (Pan & Zoom)** – Ziehen mit Maus & Finger (Pointer Events mit `touch-action: none`), Zoomen per Mausrad & Pinch-to-Zoom, saubere Trennung zwischen Klick und Drag, weiches Nachgleiten sowie dezenter Button/Shortcut (`0`/`R`) zum Zurücksetzen der Ansicht.
- [x] **T2.4:** **MIT-Lizenz & Impressum abrunden** – dezenten `MIT-Lizenz`-Link direkt neben dem Impressum unten rechts (verlinkt auf `LICENSE` auf GitHub) ergänzen und Impressum-Angaben finalisieren.

## Phase 3: Ausblick (Daten & Screenmaschine-Brücke)
- [ ] **T3.1:** Optionale **GitHub-API-Anreicherung** in `build-kosmos.yml` (letzter Push, aktuelles Release-Tag, Hauptsprache aus `meta.repo`).
- [ ] **T3.2:** Optionale Projekt-Screenshots (`.preview.png`) in `kosmos/` einbinden und im Glassmorphism-Panel darstellen.
- [ ] **T3.3:** `THEME`-Objekt in eine eigene `theme.json` auslagern (direkte Kompatibilität zur Screenmaschine-Engine).
