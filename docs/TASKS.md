# Roadmap & Arbeitspakete – Screenmaschine

## Phase 1: Bühnen-Prototyp (GitHub Pages / Projekt-Kosmos)

- [ ] **T1.1** `kosmos.profile.toml` und Beispiel-`.taxo`-Dateien anlegen
- [ ] **T1.2** Interaktive `index.html` mit Testdaten bauen (Canvas-Raum, gerichtete `&`-Linien, schwebende Glas-Panels, Polarstern „Über mich“, Sternbild Gemini ♊, Impressum)
- [ ] **T1.3** Visuelle Parameter von Anfang an sauber in ein `THEME`-Objekt auslagern
- [ ] **T1.4** GitHub Action (`build-kosmos.yml`) einrichten, die `taxo` ausführt und `kosmos.json` baut

## Phase 2: Profil & Portabler HTML5-Player

- [ ] **T2.1** `profiles/screen.profile.toml` finalisieren und mit `taxo check` gegen Beispiel-Vortrag testen
- [ ] **T2.2** Abspielmodi implementieren: Linear („Roter Faden“), Nicht-Linear („Exkurs“ mit Zurück-Sprung) und Übersicht (`O`/`Tab`)
- [ ] **T2.3** Dual-Screen-Regiepult via `BroadcastChannel` bauen (abschnittsweiser `.dj`-Sprechtext, Cue-Marker, `>`-Hinweise, Timer, Blackout `B`, Overlay-Probenmodus `T`)
- [ ] **T2.4** Starter-Trio als offene Theme-Ordner umsetzen (`kosmos`, `editorial`, `institution` inkl. Branding-Slots & `theme.override.json`)
- [ ] **T2.5** Video- & URL-Handling (lokale `.video.mp4`, `embed`/`external` + Offline-Poster-Fallback)

## Phase 3: Desktop-Werkstatt & Typst-Exporte

- [ ] **T3.1** PySide6-Grundgerüst mit Plugin-API v2.1 und atomarem Projektbaum (`.taxo` + `<Basisname>.*` als Einheit)
- [ ] **T3.2** `.taxo`/`.dj`-Editor mit Syntax-Highlighting, `taxo check`-Integration und Live-Vorschau
- [ ] **T3.3** Medien-Import-Assistent (automatische Skalierung auf Arbeitskopie + TaxoLang-Benennung + Konsistenz-Check für verwaiste Bilder)
- [ ] **T3.4** Bühnen-Studio (grafischer Theme-Editor für `theme.json`)
- [ ] **T3.5** Portabler HTML5-Export (Ein-Datei-HTML vs. ZIP-Ordner bei Videos)
- [ ] **T3.6** Typst-PDF-Vorlagen (16:9-Notfall-Präsentation inkl. Canvas-Snapshot & Anhang-Sprungmarken, A4-Handout mit QR-Codes, Referenten-Skript)

## Phase 4: Brücken & Plugins

- [ ] **T4.1** Import-Plugin für `.pptx` (PowerPoint) und `.odp` (LibreOffice Impress) → `.taxo` + Medien + Notizen
- [ ] **T4.2** SchreibmaschinePY-Brücke: Export-Preprocessor für `::: einblendung`-Blöcke (Vortrag → Artikel/Buchkapitel)
- [ ] **T4.3** Anbindung an TaxoLang Mobile (Feldnotizen direkt einhängen, Smartphone als Referenten-Spickzettel)
