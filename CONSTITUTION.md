# Verfassung (Constitution) – Screenmaschine

Diese Grundprinzipien sind unverrückbar und gelten für alle Komponenten (Profil, HTML5-Bühne, Desktop-App, Plugins und Exporte).

1. **Klartext & Langzeitarchivierung zuerst**
   Alle Inhalte liegen als offene, menschenlesbare UTF-8-Dateien (`.taxo` und optional `.dj`) vor. Kein binäres Container-Format, kein Software-Lock-in.
2. **Strikte Trennung von Inhalt, Struktur und Bühnenbild**
   Einblendungen enthalten keine starren Layout-Koordinaten oder Schriftgrößen. Das Erscheinungsbild ist vollständig über austauschbare Themes (`theme.json` + CSS-Variablen) geregelt.
3. **Null-Installations-Garantie beim Abspielen**
   Jede fertige Präsentation muss offline und ohne Installation der Desktop-App in jedem Standard-Browser lauffähig sein (Ein-Datei-HTML oder portabler Ordner inkl. Regiepult).
4. **Freiheit der Dramaturgie**
   Linearität („Roter Faden“) und Nicht-Linearität („Exkurs“ & „Raum-Übersicht“) sind gleichberechtigte Modi derselben Datenbasis.
5. **Kein Umbau am TaxoLang-Core**
   Die Screenmaschine nutzt das bestehende TaxoLang-Format über ein deklaratives Profil (`screen.profile.toml`) und konsumiert das Standard-JSON aus `taxo parse`.
6. **Atomare Medien & Original-Schutz**
   Beim Import werden Bilder als skalierte Arbeitskopien nach TaxoLang-Konvention (`<Basisname>.<suffix>.<ext>`) angelegt; Originale bleiben unangetastet. Dateien und zugehörige Medien werden in der App als untrennbare Einheit verschoben und umbenannt.
7. **Gemeinsames Ökosystem (Plugin-API v2.1)**
   Desktop-App und Plugins folgen derselben Architektur wie SchreibmaschinePY und Kochmaschine, damit Werkzeuge und Brücken (z. B. Vortrag → Artikel) nahtlos zusammenspielen.
