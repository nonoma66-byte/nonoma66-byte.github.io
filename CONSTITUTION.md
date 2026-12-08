# CONSTITUTION – Unverrückbare Grundprinzipien des Projekt-Kosmos

Dieses Dokument definiert die grundlegenden Leitplanken für **`nonoma66-byte.github.io`** (den interaktiven Projekt-Kosmos). Diese Prinzipien dürfen durch spätere Features oder Umbauten nicht verletzt werden.

## 1. TaxoLang als Single Source of Truth
- Alle Projekte, Beschreibungen, Merkmale (`#`) und gerichteten Verbindungen (`&`) werden ausschließlich als menschenlesbare Klartextdateien in `kosmos/*.taxo` gepflegt.
- Projektinhalte werden **niemals** dauerhaft doppelt im HTML- oder JavaScript-Code gepflegt (der eingebettete Minimal-Fallback dient ausschließlich dem lokalen `file://`-Notfall).

## 2. Reine Web-Standards ohne Build-Zwang
- Das Frontend besteht aus reinem HTML5, CSS und Vanilla JavaScript ohne Node.js-Toolchain, Bundler oder externe Laufzeit-Frameworks.
- Die Seite bleibt leichtgewichtig, offline-freundlich und auch in Jahren direkt im Browser verstehbar.

## 3. Strikte `THEME`-Entkopplung (Brücke zur Screenmaschine)
- Visuelle Parameter (Farben, Nebel, Partikel, Stern-Stile, Kanten-Optik, Typografie) gehören in das zentrale `THEME`-Objekt und CSS-Variablen (`--sm-*`), niemals fest verdrahtet in die Logik.
- Der Projekt-Kosmos dient als Phase-1-Prototyp für die Bühnen-Engine der **Screenmaschine**.

## 4. Offenheit, Privatsphäre & Rechtssicherheit
- **Kein Tracking, keine Cookies, keine externen CDNs oder Webfonts.**
- Quellcode und Inhalte stehen transparent unter der **MIT-Lizenz**, die auf der Webseite sichtbar verlinkt bleibt.
- Ein schlichtes **Impressum** ist jederzeit mit einem Klick erreichbar.

## 5. Qualität vor Veröffentlichung
- Vor jedem GitHub-Pages-Deployment validiert das statische `taxo`-Binary alle Dateien streng (`taxo check kosmos/ --strict`). Fehlerhafte Verweise oder fehlende Pflichtfelder verhindern kaputte Live-Stände.
