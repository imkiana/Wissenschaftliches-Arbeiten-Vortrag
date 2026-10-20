# Wissenschaftliches Arbeiten – Vortrag

Akademisches Vortragsprojekt im Rahmen des Moduls Wissenschaftliches Arbeiten.

## Autoren
* Kiana Heuser
* Finn Rensinghoff

---

## Repository-Struktur

```text
Wissenschaftliches-Arbeiten-Vortrag/
├── texte/                   # Rohtexte, Entwürfe, Notizen und Recherche
│   ├── kiana/               # Notizen von Kiana
│   ├── finn/                # Notizen von Finn
│   └── gemeinsam/           # Gemeinsame Gliederung, Ablauf- und Zeitplan
├── code/                    # Technischer Code (R & LaTeX)
│   ├── r/                   # Datenaufbereitung, Statistik und Grafikerstellung in R
│   │   ├── data/            # Rohdaten / Datensätze (.gitkeep)
│   │   └── plots/           # Aus R exportierte Grafiken für den Vortrag (.gitkeep)
│   └── latex/               # LaTeX-Beamer-Präsentation
│       ├── main.tex         # Hauptdokument für Beamer-Folien
│       ├── references.bib   # Literaturverzeichnis (BibTeX / Zotero Export)
│       ├── figures/         # Weitere Abbildungen und Grafiken
│       └── sections/        # Modulare Folienabschnitte (Einleitung, Methodik, ...)
├── .gitignore               # Ignoriert temporäre LaTeX-, R- und OS-Dateien
├── LICENSE.txt              # Urheberrechts- und Lizenzhinweis (All Rights Reserved)
└── README.md                # Projektdokumentation
```

---

## Richtlinien und Hinweise

### 1. LaTeX und Beamer
* Die Hauptdatei ist `code/latex/main.tex`.
* Semantic Line Breaks: In `.tex`-Dateien jeden Satz auf eine neue Zeile schreiben, um Versionskonflikte bei kollaborativer Bearbeitung zu minimieren.
* Kompilierung: Über LaTeXmk (`latexmk -pdf main.tex`) oder die jeweilige Entwicklungsumgebung (z. B. VS Code LaTeX Workshop, TeXstudio).

### 2. R und Datenvisualisierung
* Datenanalysen und statistische Auswertungen erfolgen in `code/r/`.
* Diagramme werden als Vektorgrafik (PDF) nach `code/r/plots/` exportiert.
* Einbindung in die Beamer-Präsentation erfolgt relativ über den Pfad `../r/plots/<dateiname>.pdf`.

### 3. Literaturverwaltung
* Verwaltung der Primär- und Sekundärliteratur über Zotero.
* Automatisierter Export nach `code/latex/references.bib` via Better BibTeX empfohlen.

---

## Dokumentation von Hilfsmitteln (KI-Erklärung)

Im Sinne der guten wissenschaftlichen Praxis und Transparenz wird der Einsatz von Hilfsmitteln dokumentiert:

* **Infrastruktur & Repository-Setup:** Das initiale technische Dateigerüst (Verzeichnisstruktur, `.gitignore` und LaTeX-Minimalvorlage) wurde unter Zuhilfenahme eines KI-Assistenten eingerichtet.
* **Wissenschaftliche Eigenleistung:** Sämtliche inhaltlichen Ausarbeitungen, Folientexte, Literaturrecherchen sowie die datenanalytischen Auswertungen in R werden vollständig eigenständig durch die Autoren erbracht.