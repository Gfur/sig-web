# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary users are academic examiners and lecturers reviewing the report **Analisis Spasial Kepadatan Penduduk dan Aksesibilitas Fasilitas Kesehatan di Kota Semarang**, typically while the author presents it in a defense or class setting. They need to judge the credibility of the analysis quickly: read the main finding, verify how the numbers were produced, and inspect the spatial evidence without fighting the interface.

## Product Purpose

A single-page interactive report that pairs population density with 1 km healthcare accessibility across the 16 kecamatan of Kota Semarang. It exists to make the report's argument inspectable: the same dataset appears as a map, comparison charts, a sortable table, and an explicit method section, and the findings are translated into an estimated priority for additional facilities. Success means an examiner understands the two faces of the gap, trusts the numbers, and can trace every figure back to its source.

## Positioning

Not a generic WebGIS or an exploratory dashboard. It is an argument-first spatial report whose map, charts, table, and method all state the same claim: high density does not automatically mean healthcare access. The gap is read in two directions—reach and load—and ends in a transparent facility-need estimate. The explicit limits of the data (OSM completeness, straight-line buffers, unweighted facilities) are part of the deliverable rather than a disclaimer.

## Operating Context

Opened on a laptop during a presentation, often projected or read side by side with the written report and QGIS output. The map is manipulated live in front of an audience, so selection, overlays, and tooltips must stay fast and legible at presentation distance. The page is also published as a static GitHub Pages site.

## Capabilities and Constraints

- Interactive Leaflet map with three indicators (density, facilities per 10.000, 1 km coverage), a collapsible legend, facility-type filters (Rumah sakit/Klinik/Praktik dokter), Buffer/Nama overlays, district detail panel, hover tooltips, and keyboard selection.
- Findings list with "Lihat di peta" actions, a 29% out-of-coverage dot grid, a density-vs-ratio scatterplot, a density-vs-coverage quadrant, a two-segment priority ranking for additional facilities, a sortable 16-row table with a "Butuh" column, and a method/data section with downloads.
- The gap section states the article's key reading: no kecamatan is both high-density and low-coverage; the gap instead splits into reach problems (peripheral districts) and load problems (dense districts with below-average facility ratios).
- Static HTML, CSS, JavaScript, and local Leaflet. No build step; data is fetched from GeoJSON/CSV and requires an HTTP server.
- All copy, statistics, and data must remain factually unchanged. The `qgis2web_.../` export is out of scope.
- Must remain responsive down to small phones and keep keyboard/screen-reader access to districts, charts, priority bars, and controls.

## Brand Commitments

The name **Semarang Sehat** and the report title stay. Language is Indonesian, formal and analytical, never promotional. Data attribution (BPS Kota Semarang, OpenStreetMap/ODbL, QGIS) must stay visible. The redesign must read as an academic spatial-analysis report, not a marketing page or an admin dashboard.

## Evidence on Hand

- `data/kecamatan.geojson`, `data/faskes.geojson`, `data/cakupan.geojson`, and `data/statistik-kecamatan.csv`.
- 16 kecamatan, 1.722.421 residents, 259 mapped facilities (216 klinik, 40 rumah sakit, 3 praktik dokter), 59.9% of city area within 1 km of a facility, an estimated 503.902 residents (29.3%) outside that coverage.
- Findings: Semarang Timur 11.894 vs Tugu 1.640 jiwa/km²; Mijen 0.83 facilities per 10.000; Tembalang 54% coverage.
- Article Table 4: density and coverage classes, uncovered area, spatial/ratio estimates, need, and priority rank for each kecamatan; city total 122 additional facility units. Tembalang is priority 1 with an estimated 18 units; Semarang Selatan and Semarang Tengah need none.
- No testimonials, partner logos, or commercial claims exist; none may be invented.

## Product Principles

1. The numbers are the argument; every visual decision serves legibility and comparison.
2. Show the method next to the claim; do not hide uncertainty or data limits.
3. One dataset, several readings: map, comparison, table, and method must agree.
4. Presentation-first: the main finding and the map must be understandable from the first screen in a defense room.
5. Keep the Semarang-specific evidence visible; do not genericize the report into a template.

## Accessibility & Inclusion

Keyboard access to district selection and sortable table headers, visible focus states, ARIA labels on the map, districts, charts, and priority bars, and `prefers-reduced-motion` support already exist and must be preserved. Contrast must meet WCAG AA at body and chart-label sizes.
