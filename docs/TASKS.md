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

## Phase 3: TaxoLang v0.2.0 & Lebendige Roadmap (erledigt)
- [x] **T3.1:** **TaxoLang-Upgrade auf `v0.2.0`** – `.github/workflows/build-kosmos.yml` auf `v0.2.0` inkl. SHA-256-Prüfung umstellen, `kosmos/TaxoLang.taxo` auf `#Meilenstein{v0.2.0}` und neue Features aktualisieren sowie Projektdoku (`README.md`, `GEMINI.md`) nachziehen.
- [x] **T3.2:** **Lebendige Roadmap (`kosmos/Roadmap.taxo.list`)** – projektübergreifende Checkliste im neuen `.taxo.list`-Nebenformat mit `@Projekt`-Verweisen, Merkmalen und Notizen anlegen, streng über `taxo check kosmos/ --strict` validieren und als `data/roadmap.json` exportieren.
- [x] **T3.3:** **Roadmap-Integration im Frontend (`index.html`)** – ruhiges Glassmorphism-Roadmap-Panel über HUD-Button/Taste `L` (Fortschritt, Status-Filter, klickbare `@`-Stern-Sprünge) sowie automatische Anzeige zugehöriger Roadmap-Posten im jeweiligen Stern-Info-Panel.

## Phase 4: Sprach-Galaxien, Sternenstaub & Werkzeug-Satelliten (erledigt)
- [x] **T4.0:** **Entfernte Sprach-Galaxien & externe Tools im Hybrid-Modell** – `kind: galaxy` + `&Speist` für Programmiersprachen (*Python*, *Rust*, *HTML/JS*) mit Tiefen-Parallaxe und sanftem Sternenstaub-Strom sowie `kind: tool` für externe Werkzeuge (automatisch als Orbit-Monde für Einzel-Tools wie *Pandoc*, *Ghostscript*, *Cooklang* und als geteilte Begleit-Satelliten für *Typst*, *PySide6*, *PyO3*).

## Phase 5: TON 618 (Datenschutz) & Komet 66-B (Easter Egg) (erledigt)
- [x] **T5.1:** **Profil, Assets & Taxo-Daten** – `kosmos/.profile.toml` um `black_hole`, `comet` und `avatar` erweitern, `assets/avatar.webp` erzeugen, `kosmos/TON_618.taxo` (DSGVO) und `kosmos/Komet_66B.taxo` (Fundstücke & Spurensicherung) anlegen, streng prüfen (`taxo check kosmos/ --strict`) und CI (`build-kosmos.yml`) um `assets/` ergänzen.
- [x] **T5.2:** **TON 618 im Canvas & Datenschutz-Link** – Schwarzes Loch unten links mit Ereignishorizont, geneigter rotierender Akkretionsscheibe, Gravitationslinsen-Halo und Spiral-Sog auf kosmischen Staub (`THEME.blackHole`) sowie dezentem HTML-Button `Datenschutz` im Footer, der dasselbe Panel öffnet.
- [x] **T5.3:** **Komet 66-B im Canvas & Easter-Egg-Panel** – Gemächliche Kurven-Flugbahn, leuchtender Kern & Schweif, sanfte Hover-Bremse (`THEME.comet`) sowie Spezial-Panel mit lokalem WebP-Avatar, zufälligem Fundstück ohne direkte Wiederholung (`Akte X / 11`) und kursiver Spurensicherungs-Fußzeile.

## Phase 6: Ausblick (Daten, Stammbaum & Screenmaschine-Brücke)
- [ ] **T4.1:** Stammbaum-/Hierarchie-Ansicht über `taxo tree kosmos/ --format json` (und optional `--format mermaid`) einbinden.
- [ ] **T4.2:** Optionale **GitHub-API-Anreicherung** in `build-kosmos.yml` (letzter Push, aktuelles Release-Tag, Hauptsprache aus `meta.repo`).
- [ ] **T4.3:** Optionale Projekt-Screenshots (`.preview.png`, angelegt via `taxo add-image`) in `kosmos/` einbinden und im Glassmorphism-Panel darstellen.
- [ ] **T4.4:** `THEME`-Objekt in eine eigene `theme.json` auslagern (direkte Kompatibilität zur Screenmaschine-Engine).
