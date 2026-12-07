# Alterskohorten Triestingtal — interaktive Seiten

Fortschreibung der Altersstruktur (unter 15 / 15–64 / 65+) der 18 Mitglieds­gemeinden
der LEADER-Region Triestingtal bis 2040, mit Diagrammen und Zeitreihen-Karten.

| Datei | Inhalt |
|---|---|
| `index.html` | **aktuelle Fassung (Version 3, Dezember 2026)**: Jahrgangsmodell ab 1.1.2026, Variante A „ÖROK-Prognose“ (Hauptvariante), B „Zuzug wie bisher“, U „ohne Zu- und Wegzug“ (Untergrenze 65+), N „NÖ-Gemeindeprognose 2020“ (nur Vergleich); Tabs „Entwicklung“ und „Karten“ |
| `version2.html` | Version 2: M1 Regionaler Trend und M2 Jahrgangsmodell, Einwohnerzahl nach NÖ-Gemeindeprognose 2020, Archiv-Varianten |
| `version1.html` | Version 1: alle Szenarien M0–M6a gleichrangig |
| `trends.html` | nur der Trend-/Szenario-Explorer (Stand Version 1) |
| `karten.html` | nur die interaktiven Karten (Stand Version 1) |

Alle Seiten sind eigenständig (Daten eingebettet, Schriften über Google Fonts CDN).

## Methodik Version 3

- **Ausgangsdaten**: STATISTIK AUSTRIA, Bevölkerung zu Jahresbeginn nach Gemeinde, Alter und
  Geschlecht, 2011–2026 (Open Data, data.statistik.gv.at).
- **Modell**: Kohorten-Komponenten-Modell nach Einzeljahren. Geburten und Sterbefälle je
  ÖROK-Prognoseregion („Pottenstein“ = 8 Triestingtal-Gemeinden, „Baden-Ebreichsdorf“, Bezirk
  Lilienfeld) auf die ÖROK-Bevölkerungsprognose 2026–2051 (ÖROK-Schriftenreihe Nr. 221, 2026)
  kalibriert. Sterbetafel Österreich 2024 als Altersmuster.
- **Varianten**: A Wanderungsbilanz laut ÖROK, je Gemeinde mit ihrer Abweichung von der Region
  2016–2025; B Wanderungsbilanz je Gemeinde wie im Mittel 2016–2025; U ohne Wanderung;
  N Einwohnerzahl folgt dem Wachstum der NÖ-Gemeindeprognose 2020 (Vergleich).
- **Rückprobe** 2016 → 2026: Personen 65+ Region +1 bis +3 %, je Gemeinde im Mittel 3–4 %.
- **Karten**: Gemeinde-Choropleth und 1-km-Raster (Siedlungsmuster Volkszählung 2021,
  Eurostat GISCO Census Grid, je Gemeinde auf den Prognosewert hochgerechnet).

Rechenskripte (außerhalb des Repos): `Analyse_Altersprojektion/v3/01_daten_extrahieren.py`,
`02_modell.py`, `03_rueckprobe.py`, `04_payload.py`; Seitenbau: `site_alterskohorten_build/edit_v4.py`, danach `edit_v4b.py`.

Stand: 2026-12-07.
