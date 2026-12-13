# 🌌 Projekt-Kosmos (`nonoma66-byte.github.io`)

Interaktive GitHub-Pages-Startseite und **Phase-1-Prototyp der [Screenmaschine](https://github.com/nonoma66-byte/Screenmaschine)** – vollständig angetrieben durch **[TaxoLang](https://github.com/nonoma66-byte/TaxoLang)**.

## So funktioniert es

1. Alle Projekte, der Polarstern („Über mich“), das Sternbild **Gemini (♊)** und die lebendige Roadmap (`kosmos/Roadmap.taxo.list`) liegen als menschenlesbare Klartextdateien in [`kosmos/`](kosmos/) (gesteuert über [`kosmos/.profile.toml`](kosmos/.profile.toml)).
2. Bei jedem Push auf `main` lädt [`.github/workflows/build-kosmos.yml`](.github/workflows/build-kosmos.yml) das statische Linux-Binary von **TaxoLang (`v0.2.0`)** inkl. SHA-256-Prüfung, validiert alle Dateien samt `.taxo.list`-Verweisen mit `taxo check kosmos/ --strict`, erzeugt `data/kosmos.json` sowie `data/roadmap.json` und veröffentlicht die Seite auf **GitHub Pages**.
3. [`index.html`](index.html) rendert den Sternenhimmel rein mit HTML5 Canvas, CSS-Variablen (`--sm-*`) und einem sauber ausgelagerten `THEME`-Objekt – ganz ohne Frontend-Build-Schritt.

## Lokal ansehen

```powershell
# Optional mit lokalem Webserver für fetch('./data/kosmos.json')
python -m http.server 8000
# Danach im Browser öffnen: http://localhost:8000
```

## Lizenz

MIT-Lizenz (siehe [`LICENSE`](LICENSE)).
