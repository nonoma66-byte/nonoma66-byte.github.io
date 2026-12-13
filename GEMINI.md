# GEMINI.md – Projektkontext & Arbeitsregeln für den Projekt-Kosmos

Dieses Dokument steuert die Zusammenarbeit mit KI-Assistenten im Repository **`nonoma66-byte.github.io`**.

## 1. Projekt-Überblick
**Projekt-Kosmos** ist die zentrale GitHub-Pages-Startseite (`https://nonoma66-byte.github.io/`) für die offene Werkzeugfamilie (*SchreibmaschinePY*, *Kochmaschine*, *TaxoLang*, *TaxoLang-Editor*, *Screenmaschine*) – angetrieben von **[TaxoLang](https://github.com/nonoma66-byte/TaxoLang)** und gleichzeitig Phase-1-Prototyp der HTML5-Bühnen-Engine von **[Screenmaschine](https://github.com/nonoma66-byte/Screenmaschine)**.

## 2. Verbindliche Quellen (Single Source of Truth)
Vor jeder Architektur- oder Code-Änderung müssen diese Dokumente beachtet werden:
- `CONSTITUTION.md` – Unverrückbare Grundprinzipien (niemals verletzen!).
- `docs/SPEC.md` – Fachliche & visuelle Spezifikation (das **Was & Warum**).
- `docs/PLAN.md` – Technische Architektur (das **Wie**: Canvas, Kamera, Pipeline).
- `docs/TASKS.md` – Aktuelle Arbeitspakete in kleinen, eigenständig testbaren Schnitten.
- `kosmos/.profile.toml` – Aktives TaxoLang-Profil (`kosmos`).

## 3. Eiserne Projekt-Grenzen
- **Keine Fremd-Frameworks / kein npm-Build:** Reines HTML5 Canvas, CSS und Vanilla JavaScript.
- **Keine externen Ressourcen:** Keine Google Fonts, keine CDN-Skripte, keine Cookies, kein Tracking.
- **Keine duplizierten Projektdaten im Code:** Neue Projekte, Texte oder Verbindungen entstehen ausschließlich in `kosmos/*.taxo`.
- **Visuelle Parameter ins `THEME`:** Neue Effekte (Nebel, Bewegung, Farben, Kanten) immer sauber über `THEME` und CSS-Variablen (`--sm-*`) konfigurierbar halten.
- **Spec-Driven Development:** Bei Verhaltens- oder Design-Änderungen zuerst `docs/SPEC.md` aktualisieren, dann den Code anpassen.

## 4. Arbeitsweise & Qualitätssicherung
- **Sprache:** Kommunikation und Code-Kommentare auf **Deutsch**; technische Bezeichner (Variablen, Funktionen, CSS-Klassen, JSON-Keys) sauber auf **Englisch**.
- **Kleine vertikale Schnitte:** Schrittweise entlang `docs/TASKS.md` vorgehen; jeder Schnitt muss direkt im Browser (Maus **und** Touch) prüfbar sein.
- **TaxoLang-Prüfung:** Nach jeder Änderung in `kosmos/` zwingend `taxo check kosmos/ --strict` ausführen und `data/kosmos.json` sowie `data/roadmap.json` per `taxo parse` aktuell halten (das statische Linux-Binary `v0.2.0` übernimmt dies auf GitHub Actions automatisch).
- **Barrierearmut & Ruhe:** Animationen bleiben ruhig und respektieren `prefers-reduced-motion`.
