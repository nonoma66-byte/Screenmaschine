# Projektkontext für KI-Assistenten – Screenmaschine

## Projektüberblick
**Screenmaschine** ist eine offene, textbasierte Präsentations-Werkstatt und HTML5-Bühnen-Engine auf Basis von **TaxoLang**. Sie gehört zur Werkzeugfamilie rund um **SchreibmaschinePY**, **Kochmaschine** und **TaxoLang** („Eine-KI-ein-Mann-Projekt“).

## Geschwisterprojekte & Schnittstellen
* **TaxoLang (`nonoma66-byte/TaxoLang`):** Liefert das `.taxo`-Format, die Profil-Kaskade (`screen.profile.toml`) sowie `taxo parse` / `taxo check` (Rust-CLI, später PyO3/Maturin).
* **SchreibmaschinePY (`nonoma66-byte/Schreibmaschine`):** Liefert die PySide6-Desktop-Architektur, die gemeinsame **Plugin-API v2.1** (`AppContext`), die Nuitka-Build-Pipeline (`build.ps1`) und die Djot-Brücke (`::: einblendung`-Blöcke im Vortragsmanuskript).
* **Kochmaschine (`nonoma66-byte/Kochmaschine`):** Teilt dieselbe Desktop-Architektur, das Typst-Alltagsdruck-Muster und das leichtgewichtige Offline-JSON-Konzept für mobile Begleit-Apps.
* **Projekt-Kosmos (`nonoma66-byte.github.io`):** Fungiert als Phase-1-Prototyp der HTML5-Canvas-Bühne.

## Verbindliche Arbeitsregeln
1. **Spec-Driven Development:** Vor neuen Features immer `CONSTITUTION.md`, `docs/SPEC.md` und `docs/PLAN.md` prüfen.
2. **Kein TaxoLang-Core-Fork:** Fachliche Anforderungen der Screenmaschine werden ausschließlich im Profil (`screen.profile.toml`) oder in der App/Engine gelöst.
3. **Dateinamen ohne Nummern:** Einblendungen tragen zeitlose Basisnamen (`Thema.taxo`), niemals führende Sortiernummern.
4. **Theme-Entkopplung:** Im Player (`player/`) dürfen keine Farben, Motive oder Partikel hart verdrahtet werden – alles läuft über `theme.json` und CSS-Variablen (`--sm-*`).
5. **Sprache & Stil:** Dokumentation, UI-Texte und Commit-Nachrichten auf Deutsch; Code-Bezeichner klar und konsistent.
