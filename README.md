# 🎬 Screenmaschine

**Offene, textbasierte Präsentations-Werkstatt und HTML5-Bühnen-Engine auf Basis von [TaxoLang](https://github.com/nonoma66-byte/TaxoLang) – linear & nicht-linear, ohne Software-Lock-in und ohne Installation auf jedem Rechner abspielbar.**

---

## 💡 Die Idee

Starre Folienstapel, verschobene Textboxen und proprietäre Binärdateien stehen gutem Erzählen oft im Weg. **Screenmaschine** geht den umgekehrten Weg:

* **Klartext statt Container-Zwang:** Eine Präsentation ist ein normaler Ordner mit langzeitstabilen `.taxo`-Einblendungen, skalierten Medien und optional einem `.dj`-Vortragsmanuskript – direkt im Texteditor pflegbar und per Git versionierbar.
* **Linear UND Nicht-Linear:** Per Leertaste fliegst du entspannt dem **Roten Faden** entlang. Kommt eine Publikumsfrage, klickst du einfach auf eine `&Vertieft`- oder `&Querverweis`-Verbindung, springst zum Detail-Knoten und per `Zurück` exakt an deine Stelle zurück.
* **Null-Installations-Garantie:** Fertige Präsentationen laufen offline als eigenständige HTML5-Datei (oder portables ZIP bei lokalen Videos) in jedem Browser – inklusive synchronisiertem Dual-Screen-Regiepult.
* **Vom Vortrag zum Fachartikel:** Über `::: einblendung`-Marker im Djot-Manuskript bleiben Sprechertext, Einblendungen und ein späterer Beitrag in [SchreibmaschinePY](https://github.com/nonoma66-byte/Schreibmaschine) eine einzige Quelle.

---

## ✨ Geplante Highlights

### 🎭 Bühne & Dual-Screen-Regiepult
* **Drei Abspielmodi:** Linear (*Roter Faden*), Nicht-Linear (*Exkurs*) und Gesamtübersicht (*Raum / Kosmos* per `O` oder `Tab`).
* **Zwei-Fenster-Cockpit:** Bildschirm 2 zeigt die ablenkungsfreie Bühne; Bildschirm 1 zeigt dein Regiepult (lokal offline über `BroadcastChannel` oder zwei Qt-Fenster synchronisiert).
* **Sprechertext ohne Teleprompter-Stress:** Dein `.dj`-Vortragstext wird abschnittsweise angezeigt – mit einem unübersehbaren Signal-Balken (`[ ▶ KLICK: Einblendung „...“ ]`) exakt am nächsten Wechsel, deinen `>`-Regieanweisungen, Timer, Exkurs-Buttons, Video-Steuerung und Blackout (`B`).
* **Probenmodus:** Taste `T` legt das Regiepult auf einem einzelnen Bildschirm als halbtransparentes Overlay über die Bühne.

### 🎨 Austauschbare Bühnen-Themes (ohne App editierbar)
Die Engine kennt nur Knoten, Kanten, Kamera-Fahrten und Panels – keine festen Motive. Jedes Theme ist ein offener Ordner (`theme.json`, optionale `style.css` mit CSS-Variablen `--sm-*` und `assets/`). Mitgeliefert wird ein **Starter-Trio**:

| Theme | Standard-Modus | Einsatzzweck |
| :--- | :--- | :--- |
| **`kosmos`** | Nicht-linear (Canvas-Raum) | Projekte, Wissensnetze, freie Vorträge mit Partikeln & Leuchtlinien |
| **`editorial`** | Linear (Ruhige Bühne) | Fachvorträge, Natur & Kultur, starke Typografie, Vollbild-Fotos |
| **`institution`** | Linear oder Cluster (Branding) | Behörden, Vereine & Unternehmen (Logo, Hausfarbe, Fußzeile, hoher Kontrast) |

Über eine winzige `theme.override.json` (`"extends": "institution"`) lassen sich Corporate-Design-Anpassungen direkt im Präsentationsordner vornehmen – ganz ohne Code.

### 🖨 Exporte & Medien
* **Portabler HTML5-Export:** Ein-Datei-HTML für den USB-Stick oder portables ZIP (`index.html` + `assets/`) bei lokalen Videos (`.video.mp4`). Externe Videos & Webseiten unterstützen `embed`/`external` samt Offline-Poster-Fallback.
* **Typst-PDF-Export (inkl. PDF/A):** Erzeugt aus demselben JSON drei Ausgaben:
  1. **Notfall-Präsentation (16:9)** inkl. schrittweisem Aufdecken und klickbaren PDF-Sprungmarken zu `&Vertieft`-Anhangsfolien.
  2. **Publikums-Handout (DIN A4)** mit Bildern, automatischen Bildnachweisen und QR-Codes für Videos/URLs.
  3. **Referenten-Skript (DIN A4)** mit vollständigem Sprechtext und eingebetteten Mini-Vorschauen.
* **Atomare Medien:** Eingefügte Bilder werden automatisch als skalierte Arbeitskopie nach TaxoLang-Konvention (`<Basisname>.<suffix>.<ext>`) angelegt; Originale bleiben unangetastet. Beim Verschieben oder Umbenennen wandern Datei und Medien als Einheit mit.

### 🧩 Plugins & Ökosystem (Plugin-API v2.1)
* **SchreibmaschinePY-Brücke:** Verwandelt das `.dj`-Vortragsmanuskript auf Knopfdruck in einen fertigen Artikel oder ein Buchkapitel (`::: einblendung` wird zur Abbildung, zum Infokasten oder ausgeblendet).
* **Import-Plugin (`.pptx` / `.odp`):** Befreit bestehende PowerPoint- und LibreOffice-Präsentationen von starren Layouts und überführt Titel, Texte, Bilder und Notizen sauber in `.taxo`-Dateien.
* **TaxoLang Mobile:** Exkursions- und Feldnotizen im `.taxo`-Format lassen sich direkt in Vorträge einhängen.

---

## 📝 Ein kurzes Beispiel

**Einblendung (`TaxoLang_Kern.taxo`):**
```taxo
---
kind: slide
lang: de
parent: Grundlagen
title: TaxoLang im Kern
layout: split
media:
  slide:
    author: "Sven Hertel"
    license: "CC-BY-SA 4.0"
---

== Kernaussage ==
Reiner UTF-8-Klartext ohne Layout-Ballast – auch in 50 Jahren noch ohne Spezialsoftware lesbar.

&Naechste{Buehnen_Themes}
&Vertieft{Profil_Kaskade}

> Regie: Kurz wirken lassen, bevor das nächste Beispiel eingeblendet wird.
```

**Vortragsmanuskript (`vortrag.dj`):**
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

## 🤝 Über dieses Projekt: Ein „Eine-KI-ein-Mann-Projekt“

*„Developed by Gemini and a Human“*

**Screenmaschine** entsteht im Rahmen derselben offenen Werkzeugfamilie wie [SchreibmaschinePY](https://github.com/nonoma66-byte/Schreibmaschine), [Kochmaschine](https://github.com/nonoma66-byte/Kochmaschine) und [TaxoLang](https://github.com/nonoma66-byte/TaxoLang) – gemeinsam im Tandem mit **Google Gemini** nach dem **Spec-Driven-Development**-Prinzip.

---

## 📚 Dokumentation & Fahrplan

Das Projekt befindet sich in der **Spezifikations- und Prototyp-Phase**:

* [`CONSTITUTION.md`](CONSTITUTION.md) – Unverrückbare Grundprinzipien
* [`docs/SPEC.md`](docs/SPEC.md) – Vollständige fachliche Spezifikation (v0.1)
* [`docs/PLAN.md`](docs/PLAN.md) – Technischer Architektur-Plan (`core/`, `desktop/`, `player/`, `themes/`, `templates/`)
* [`docs/TASKS.md`](docs/TASKS.md) – Roadmap & Arbeitspakete (Phase 1 startet mit dem interaktiven Projekt-Kosmos auf GitHub Pages)
* [`GEMINI.md`](GEMINI.md) – Projektkontext & Arbeitsregeln für KI-Assistenten

---

## 🤝 Mitmachen & Feedback

Ideen für weitere Bühnen-Themes (z. B. Herbarium, Archiv, Wissenschaft), Erfahrungen aus dem Vortragsalltag oder Wünsche für das Behörden-/Branding-Theme sind jederzeit willkommen – öffne gern ein Issue oder eine Discussion!

## 📄 Lizenz

Veröffentlicht unter der **MIT-Lizenz** (Details siehe [`LICENSE`](LICENSE)).
