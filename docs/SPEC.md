# Fachliche Spezifikation (SPEC) – Screenmaschine

**Status:** Entwurf v0.1 | **Geltungsbereich:** `core/`, `desktop/`, `player/`, `themes/`, `plugins/`, `templates/`

---

## 1. Zielsetzung & Abgrenzung

**Screenmaschine** ist eine offene, textbasierte Präsentations-Werkstatt und Bühnen-Engine auf Basis von **TaxoLang**. Sie bricht mit starren Folienstapeln und Software-Lock-in: Inhalte liegen als langzeitstabile Klartext-Dateien (`.taxo` und optional `.dj`) vor, lassen sich sowohl **linear** als auch **nicht-linear** präsentieren, ohne Installation auf jedem fremden Rechner abspielen und nahtlos in **SchreibmaschinePY** zu Artikeln oder Buchkapiteln weiterverarbeiten.

| Komponente | Rolle | Zielgruppe / Einsatzort |
| :--- | :--- | :--- |
| **Screenmaschine Desktop** | Werkstatt (Struktur, `.taxo`-Editor, Medien-Import, Bühnen-Studio, Export) | PC / Laptop (Windows / Linux, PySide6) |
| **Bühnen-Player (HTML5/JS)** | Eigenständige, offline-fähige Präsentations-Engine inkl. Regiepult | Jeder Browser (USB-Stick, Beamer-PC, GitHub Pages) |
| **TaxoLang-Profil (`screen`)** | Deklaratives Datenmodell für Einblendungen, Pfade, Medien & Notizen | `taxo`-CLI (Rust) & Desktop-App |
| **Typst-Export (`templates/`)** | Druck- und Archiv-Ausgabe (Notfall-Folien, Handout, Referenten-Skript) | Behörden, Vereine, Fachvorträge (inkl. PDF/A) |
| **Plugins (`plugins/`)** | Erweiterungen über die gemeinsame Plugin-API v2.1 (`.pptx`/`.odp`-Import, Bild-Skalierung, SchreibmaschinePY-Brücke) | Screenmaschine Desktop & SchreibmaschinePY |

---

## 2. Dateiformate & Konventionen (Single Source of Truth)

Eine Präsentation ist ein gewöhnlicher Ordner ohne binäres Container-Format. Er lässt sich per Git versionieren und direkt im Texteditor pflegen:

* **Einblendungen (`*.taxo`):** Jede Einblendung ist eine eigenständige `.taxo`-Datei nach dem TaxoLang Core-Standard v0.1.1.
  * **Zeitlose Basisnamen:** Dateinamen tragen bewusst *keine* führenden Nummern (z. B. `Flechten_Habitat.taxo` statt `03_Flechten.taxo`), damit das Umsortieren der Vortragsreihenfolge keine Dateien oder Bildzuordnungen bricht.
  * **Hierarchie & Ordnung:** Thematische Gruppen entstehen über `parent:` / `parents:`, der lineare „Rote Faden“ über `&Naechste{...}`, eine zentrale Reihenfolge-Liste (`pfad.yaml`) oder die Marker im Vortragstext.
  * **Regieanweisungen:** Alle `>`-Zeilen bleiben laut TaxoLang-Spec als strukturiertes Element erhalten und erscheinen ausschließlich im Regiepult (nicht auf der Bühne).
* **Medien (Bilder & lokale Videos):** Liegen nach TaxoLang-Konvention mit exakt identischem Basisnamen im selben Ordner wie ihre `.taxo`-Datei (`<Basisname>.<suffix>[.<nummer>].<ext>`).
  * **Bilder:** Werden beim Einfügen über das Import-Plugin automatisch als skalierte Arbeitskopie (z. B. max. 2560 px Kantenlänge, JPEG/WebP) passend umbenannt angelegt; das Original bleibt unangetastet.
  * **Videos & URLs:** Lokale Clips liegen als Sidecar (`<Basisname>.video.mp4`) neben der `.taxo`-Datei (optional mit `<Basisname>.poster.jpg`). Externe Videos und Webseiten stehen als `video:` oder `url:` im YAML-Frontmatter und unterstützen die Modi `embed` (Iframe-Panel) sowie `external` (Browser-Tab) inkl. Offline-Fallback auf das Poster-Bild.
  * **Metadaten & Lizenzen:** Vererbungskaskade (`.profile.toml` → `media.default` → `media.<suffix>`) für automatische Bildnachweise auf Bühne und Handout.
* **Vortragsmanuskript (optional `*.dj`):** Ein vollständiger, in Djot verfasster Sprechtext, in dem der Start jeder Einblendung explizit markiert ist:

```djot
In der Biologie und im Archivwesen gibt es mächtige Standards,
doch sie sind für Maschinen gebaut, nicht für Menschen.

::: einblendung
id: TaxoLang_Kern
mode: bild_und_zitat
:::

Genau diese Lücke schließt TaxoLang als reines Klartext-Format.
```

---

## 3. TaxoLang-Profil (`screen.profile.toml`)

Die Screenmaschine benötigt keinen Umbau am TaxoLang-Core. Alle fachlichen Regeln liegen deklarativ im Profil `.profile.toml` im Präsentationsordner (automatische Auflösung über die 5-Stufen-Kaskade):

```toml
[profile]
name = "screen"
version = "0.1.0"
spec_version = "0.1.1"
description = "Profil für lineare und nicht-lineare Präsentationen in der Screenmaschine."
file_extension = ".taxo"

[taxonomy]
hierarchy_field = "parent"
multi_parent_field = "parents"
kind_field = "kind"
allowed_kinds = [
    "title",        # Einstiegs- oder Kapitel-Einblendung
    "slide",        # Reguläre Einblendung (Text, Bild, Kombination)
    "cluster",      # Übergeordneter Themenknoten / Sternbild
    "quote",        # Vollbild-Zitat / Kernaussage
    "media",        # Bild-, Diagramm- oder Video-Fokus
    "link",         # Externe URL / Live-Demo
]

[frontmatter]
required = ["kind", "lang"]
optional = [
    "parent", "parents", "title", "subtitle",
    "layout",       # z. B. "default", "split", "fullscreen", "quote"
    "url",          # Externe Webseite
    "url_mode",     # "embed" | "external"
    "video",        # Externe Video-URL (YouTube, PeerTube, Vimeo)
    "weight",       # Visuelle Gewichtung im Raum-Modus (1–5)
    "coords",       # Optionale Fix-Koordinaten { x: 0.5, y: 0.3 }
    "media",        # Bild-/Video-Metadaten (author, license, caption)
]

[sigils.names]
qualifiers = ["short", "de", "en", "cue"]

[sigils.traits]
recommended = ["Dauer", "Thema", "Quelle", "Status"]

[sigils.relations]
allowed = [
    "Naechste",     # Linearer Standard-Pfad („Roter Faden“)
    "Vertieft",     # Spontaner Exkurs zu Details / Belegen
    "Querverweis",  # Thematische Querverbindung im Wissensraum
    "BautAuf",      # Logische oder historische Abfolge
]

[media]
suffixes = ["default", "slide", "bg", "poster", "video", "diagram"]
require_attribution = false
```

---

## 4. Funktionsumfang: Screenmaschine Desktop (`desktop/`)

Die Desktop-Anwendung nutzt das bewährte PySide6-Grundgerüst, das Theme-System, die Befehlspalette (`Strg+P`), den Nuitka-Build (`build.ps1`) und die **Plugin-API v2.1** aus **SchreibmaschinePY** und **Kochmaschine**:

* **Projektbaum & Atomare Einheiten:** Rekursive Ordneransicht des Präsentationsprojekts. Eine `.taxo`-Datei und alle zugehörigen Medien (`<Basisname>.*`) werden als untrennbare Einheit behandelt – beim Verschieben oder Umbenennen wandern Bilder/Videos automatisch mit (inkl. optionaler Aktualisierung von `@`/`&`-Verweisen und `::: einblendung`-Markern).
* **Konsistenz-Check:** Bindet `taxo check` ein (tote Verweise, Pflichtfelder, fehlende Bildnachweise) und erkennt verwaiste Medien, falls Dateien außerhalb der App im Dateimanager verschoben wurden.
* **Editor & Live-Vorschau:** `.taxo`- und `.dj`-Editor mit Syntax-Highlighting neben einer Live-Vorschau der aktuellen Einblendung oder des Gesamtgraphen.
* **Medien-Import-Assistent:** Fügt Fotos per Drag-and-Drop ein, erstellt automatisch skalierte Arbeitskopien mit passendem TaxoLang-Suffix und trägt Urheber-/Lizenzfelder ein.
* **Bühnen-Studio (Theme-Editor):** Grafischer Editor für Hintergrundbilder, Farben, Knoten-Stile, Kanten-Optik und Branding-Slots; liest und schreibt direkt standardkonforme `theme.json`-Dateien.

---

## 5. Bühne & Dual-Screen-Regiepult

Die Engine trennt strikt zwischen **Wissensraum** (alle Knoten & Relationen) und **Abspielmodus**:

### 5.1 Die drei Abspielmodi
1. **Linear („Roter Faden“):** Leertaste / Presenter führt Schritt für Schritt durch die definierte Reihenfolge (aus `::: einblendung`-Markern, `pfad.yaml` oder `&Naechste`-Ketten).
2. **Nicht-Linear („Exkurs“):** Bei Publikumsfragen genügt ein Klick auf eine `&Vertieft`- oder `&Querverweis`-Verbindung; die Bühne wechselt zum Detail-Knoten und kehrt per `Zurück` exakt an die vorherige Stelle auf dem Roten Faden zurück.
3. **Übersicht („Raum / Kosmos“):** Taste `O` oder `Tab` zoomt jederzeit in die Gesamtansicht aller Cluster und Knoten heraus.

### 5.2 Zwei-Fenster-Betrieb (Bühne & Regiepult)
* **Bildschirm 2 (Bühne):** Ablenkungsfreies Vollbild ohne Steuerelemente.
* **Bildschirm 1 (Regiepult):** Synchronisiert sich in der Desktop-App über zwei Qt-Fenster und im reinen Browser-Export lokal und offline über die `BroadcastChannel`-API.
* **Sprechertext & Cue-Marker:** Statt eines laufenden Teleprompters wird der `.dj`-Vortragstext abschnittsweise angezeigt (gesprochene Absätze leicht ausgegraut). Exakt an den `::: einblendung`-Stellen leuchtet ein prominenter Signal-Balken (`[ ▶ KLICK: Einblendung „...“ ]`) als visuelles Signal im Augenwinkel.
* **Cockpit-Funktionen:** Anzeige der `>`-Regieanweisungen, Mini-Vorschau (aktuell & nächstfolgend), kontextbezogene Exkurs-Buttons (`&Vertieft` / `&Querverweis`), Video-Steuerung (Start/Pause/Ton direkt vom Regiepult), Vortrags-Timer und Blackout-Taste (`B`).
* **Ein-Bildschirm-Probenmodus:** Taste `T` legt das Regiepult als halbtransparentes Overlay direkt über die Bühne.

---

## 6. Modulares Theme-System & Starter-Trio

Die Engine kennt keine Sterne oder Motive, sondern ausschließlich Knoten, Kanten, Kamera-Fahrten und Panels. Das visuelle Erscheinungsbild ist vollständig austauschbar und auch ohne Desktop-App im Texteditor pflegbar (Open-Source- / Open-Access-Prinzip).

### 6.1 Die drei Standard-Themes

| Theme | Standard-Modus | Zielgruppe & Einsatz | Referenz-Funktion |
| :--- | :--- | :--- | :--- |
| **`kosmos`** | Nicht-linear (Canvas-Raum) | Projekte, Wissensnetze, freie Vorträge | Raum-Koordinaten, Partikel, leuchtende `&`-Kanten, Kameraflüge |
| **`editorial`** | Linear (Ruhige Bühne) | Fachvorträge, Natur/Flechten, Kultur, Lesungen | Starke Typografie, Vollbild-Fotos, sanfte Überblendungen, Bildnachweise |
| **`institution`** | Linear oder Cluster (mit Branding) | Behörden, Vereine, Unternehmen, Hochschulen | Feste Corporate-Design-Slots (Logo, Hausfarbe, Fußzeile, hohe Kontraste) |

### 6.2 Struktur & Vererbung
Jedes Theme ist ein offener Ordner (`theme.json`, optionale `style.css` mit CSS-Variablen `--sm-*`, `assets/`). Einzelne Präsentationen überschreiben nur gewünschte Werte über eine lokale `theme.override.json` (`"extends": "institution"`), die sich als kompaktes ZIP-Paket intern weitergeben lässt.

---

## 7. Exporte & Null-Installations-Garantie

### 7.1 Portabler HTML5-Export (ohne App abspielbar)
* **Ein-Datei-HTML (`vortrag.html`):** Bündelt Player, Theme, JSON-Daten und Bilder (Base64) in einer einzigen Datei für den USB-Stick.
* **Portabler Ordner / ZIP:** Wird automatisch gewählt, sobald lokale Videos (`.video.mp4`) enthalten sind (`index.html` + `assets/`), um den Speicherverbrauch gering zu halten.
* **Regiepult inklusive:** Beide HTML-Exporte unterstützen per Tastendruck (`R`) das Öffnen des synchronisierten Regiepult-Fensters im Browser.

### 7.2 Typst-PDF-Export (`templates/`)
Typst liest direkt das von `taxo parse` erzeugte JSON sowie die `theme.json` ein und generiert drei Ausgabeformate (optional archivfest als **PDF/A**):
1. **Notfall-Präsentation (16:9):** Statisches Backup im gewählten Bühnen-Theme inkl. schrittweisem Aufdecken (*Subslides* via Polylux/Touying) und klickbaren internen PDF-Sprungmarken zu `&Vertieft`-Anhangsfolien (samt `↩ Zurück`-Button).
2. **Publikums-Handout (DIN A4):** Sauberes Skript mit Bildern, automatischen Bildnachweisen, Poster-Standbildern plus QR-Codes für Videos/URLs und Notiz-Spalte (ohne interne `>`-Hinweise).
3. **Referenten-Skript (DIN A4):** Vollständiger `.dj`-Vortragstext mit eingebetteten Mini-Vorschauen an jedem `::: einblendung`-Marker.

**Hintergrund-Rettung ins PDF (3 Stufen):** Textur-/Branding-Themes nutzen ihre `background`-Assets direkt in Typst; dynamische Canvas-Themes (`kosmos`) rendern beim Export wahlweise ein 4K-Standbild oder pro Einblendung einen Kamera-Schnappschuss als PNG-Hintergrund; reine CLI-Nutzer erhalten einen Vektor-/Verlaufs-Fallback direkt aus `theme.json`.

---

## 8. Brücken & Plugins (Plugin-API v2.1)

* **SchreibmaschinePY-Brücke:** Ein gemeinsames Plugin verwandelt das `.dj`-Vortragsmanuskript über einen Export-Preprocessor in einen fertigen Fachartikel oder ein Buchkapitel. `::: einblendung`-Blöcke werden wahlweise als Abbildungen (inkl. Bildnachweis aus TaxoLang), als Infokästen/Zitate oder ausgeblendet exportiert.
* **Import-Plugin (`.pptx` / `.odp`):** Extrahiert Folientitel, Texte, Bilder (direkt als `<Basisname>.slide.*`) und Referentennotizen (als `>`-Blöcke oder `.dj`-Manuskript) aus PowerPoint- und LibreOffice-Dateien. Starre Layouts werden bewusst verworfen und durch das gewählte Screenmaschine-Theme ersetzt.
* **Synergie zu TaxoLang Mobile:** Auf Exkursionen angelegte `.taxo`-Feldnotizen inklusive Standortfotos liegen bereits im kompatiblen Format vor und lassen sich direkt in Vorträge einhängen. Ein geplanter Vortragsmodus in der mobilen App kann das Offline-JSON nutzen, um Smartphone/Tablet per WakeLock als Referenten-Spickzettel und Timer zu verwenden.

---

## 9. Entwicklungsphasen (Roadmap)

1. **Phase 1 – Bühnen-Prototyp (GitHub Pages):** Aufbau des interaktiven **Projekt-Kosmos** (`index.html` + `kosmos.json` aus `taxo parse`) mit von Beginn an sauber ausgelagertem `THEME`-Objekt.
2. **Phase 2 – Profil & Portabler Player:** Veröffentlichung von `screen.profile.toml`, Ausbau der HTML-Engine um linearen/nicht-linearen Modus, Dual-Screen-Regiepult (`BroadcastChannel`) und das Theme-Starter-Trio (`kosmos`, `editorial`, `institution`).
3. **Phase 3 – Desktop-Werkstatt & Typst:** Eigenständige PySide6-App auf Basis von SchreibmaschinePY/Kochmaschine (atomarer Projektbaum, Editor, Bild-Skalierung, Bühnen-Studio, HTML- & Typst-PDF-Export).
4. **Phase 4 – Brücken-Plugins:** `.pptx`/`.odp`-Import-Plugin, SchreibmaschinePY-Artikel-Bridge und optionale Anbindung an TaxoLang Mobile.
