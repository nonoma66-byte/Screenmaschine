# Technischer Architektur-Plan – Screenmaschine

## 1. Repository-Struktur

```text
Screenmaschine/
├── CONSTITUTION.md
├── GEMINI.md
├── docs/
│   ├── SPEC.md
│   ├── PLAN.md
│   └── TASKS.md
├── profiles/
│   └── screen.profile.toml      # TaxoLang-Profil für Einblendungen
├── player/                      # Eigenständige HTML5/CSS/JS-Bühnen-Engine
│   ├── index.html
│   ├── engine.js                # Kamera, Canvas, Linear/Exkurs, BroadcastChannel
│   └── presenter.js             # Dual-Screen-Regiepult & Overlay-Modus
├── themes/                      # Starter-Trio (offen & ohne App editierbar)
│   ├── kosmos/
│   ├── editorial/
│   └── institution/
├── core/                        # Python-Kernlogik (Projektbaum, atomare Medien, Exporte)
├── desktop/                     # PySide6-Werkstatt (Plugin-API v2.1, Bühnen-Studio)
├── plugins/                     # .pptx/.odp-Import, Bild-Skalierung, SchreibmaschinePY-Bridge
└── templates/                   # Typst-Vorlagen (16:9-Backup, Handout, Referenten-Skript)
```

## 2. Datenfluss (End-to-End)

1. **Quelle:** Präsentationsordner mit `.profile.toml`, `*.taxo`, Medien (`<Basisname>.*`) und optionalem Vortragsmanuskript (`*.dj` mit `::: einblendung`-Markern).
2. **Parsing & Prüfung:** `taxo check` validiert Syntax, Pflichtfelder und `&`-Verweise; `taxo parse` liefert das strukturierte JSON (später direkt über PyO3/Maturin eingebunden).
3. **Bühne (`player/`):** Liest das JSON und die aktive `theme.json` (inkl. `theme.override.json`). Synchronisiert Bühne und Regiepult im Browser über `BroadcastChannel`, in der Desktop-App über zwei Qt-Fenster.
4. **Exporte:**
   * **HTML5:** Ein-Datei-HTML (Base64-Bilder) oder portables ZIP (`index.html` + `assets/`), sobald lokale Videos (`.video.mp4`) enthalten sind.
   * **Typst-PDF:** Liest JSON und `theme.json` direkt ein (`json(...)`), erzeugt 16:9-Notfall-Folien (mit internen PDF-Sprungmarken für `&Vertieft`), A4-Handout (inkl. QR-Codes für Videos/URLs) und Referenten-Skript.

## 3. Wiederverwendung aus Geschwisterprojekten

* **SchreibmaschinePY:** PySide6-Fensterarchitektur, Plugin-API v2.1 (`AppContext`), Befehlspalette (`Strg+P`), Nuitka-Build (`build.ps1`) und Typst-Export-Pipeline.
* **TaxoLang:** `taxo`-CLI (statisches Linux-ELF via `cargo-zigbuild` & Windows-EXE), Profil-Kaskade und Medien-Konvention.
* **Projekt-Kosmos (GitHub Pages):** Liefert die erste Ausbaustufe der HTML5-Canvas-Engine (`player/`).
