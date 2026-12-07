# Alterskohorten Triestingtal — interaktive Seiten

Fortschreibung der Altersstruktur (unter 15 / 15–64 / 65+) der 18 Mitglieds­gemeinden
der LEADER-Region Triestingtal bis 2040, in acht Szenarien (M0–M6a), mit Trend-Explorer
und Zeitreihen-Karten.

| Datei | Inhalt |
|---|---|
| `index.html` | **vereinfachte Fassung (Version 2)** — Kern M1 Regionaler Trend (früher M2) und M2 Jahrgangsmodell (früher M3), Einwohnerzahl als Bandbreite (NÖ-Gemeindeprognose ↔ bisherige Entwicklung), Archiv A1–A5 und M2a eingeklappt; Tabs „Entwicklung“ und „Karten“ |
| `version1.html` | bisherige kombinierte Fassung (Version 1) mit allen Szenarien gleichrangig |
| `trends.html` | nur der Trend-/Szenario-Explorer |
| `karten.html` | nur die interaktiven Karten (Jahres-Slider 2011–2040) |

Alle Seiten sind eigenständig (Daten eingebettet, Schriften über Google Fonts CDN).

## Methodik

Ausführlich im Analysepaket:
`outputs/altersprojektion_triestingtal/README.md`, `…/METHODIK.md`,
`…/karten/KARTEN_METHODIK.md`.

Kurz:
- **M0–M5** — Anteilsfortschreibung in 3 Altersklassen (Struktur- × Gesamtbevölkerungs-Pfad).
  M2 „regional verankert" ist die empfohlene Hauptvariante.
- **M6 / M6a** — jahrgangsweises Kohorten-Komponenten-Modell (Einzeljahrgänge STAT Austria
  OGD 2024 + Periodensterbetafel 2024). M6a = annahmearme Untergrenze für 65+.
- **Karten** — Gemeinde-Choropleth (exakt) und 1-km-Raster (dasymetrisch: Siedlungsmuster
  Volkszählung 2021, je Gemeinde auf den projizierten Wert reskaliert).

Datenquellen: STATISTIK AUSTRIA (AEST, OGD Bevölkerung nach Alter, Sterbetafel),
Land NÖ / ÖROK (Gemeinde- und Regionalprognose), Eurostat GISCO Census Grid 2021.

Stand: 2026-09-09.
