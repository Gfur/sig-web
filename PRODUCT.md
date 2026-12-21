# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences share the page. First-time readers arrive from a shared link and need the main spatial finding within seconds, with the map as the lead evidence. Academic examiners and lecturers reviewing **Analisis Spasial Kepadatan Penduduk dan Aksesibilitas Fasilitas Kesehatan di Kota Semarang** need to verify how the numbers were produced without the long explanation getting in the way of the evidence.

## Product Purpose

A map-first interactive brief that pairs population density with 1 km healthcare accessibility across the 16 kecamatan of Kota Semarang. The map carries the argument; a few key numbers, charts, and a sortable table let readers inspect it, while method, definitions, limitations, and downloads stay available on demand. Success means a first-time reader gets the gap in seconds and an examiner can still trace every figure back to its source.

## Positioning

Not a generic WebGIS, an exploratory dashboard, or a long-form report. It is an argument-first spatial briefing whose map, charts, and table all state the same claim: high density does not automatically mean healthcare access. The gap is read in two directions—reach and load—and ends in a transparent facility-need estimate. The explicit limits of the data (OSM completeness, straight-line buffers, unweighted facilities) are still part of the deliverable, available in the method details rather than blocking the main reading.

## Operating Context

Opened both from a shared social link on a phone or laptop and on a projector during a defense. The map is the first thing on screen and is manipulated live in front of an audience, so selection, overlays, and tooltips must stay fast and legible at presentation distance. The page is published as a static GitHub Pages site.

## Capabilities and Constraints

- Interactive Leaflet map with three indicators (density, facilities per 10.000, 1 km coverage), a collapsible legend, facility-type filters (Rumah sakit/Klinik/Praktik dokter), Buffer/Nama overlays, district detail panel, hover tooltips, and keyboard selection.
- Findings list with "Lihat di peta" actions, a 29% out-of-coverage dot grid, a density-vs-ratio scatterplot, a density-vs-coverage quadrant, a two-segment priority ranking for additional facilities, a sortable 16-row table with a "Butuh" column, and a method/data section with downloads.
- The gap section states the article's key reading: no kecamatan is both high-density and low-coverage; the gap instead splits into reach problems (peripheral districts) and load problems (dense districts with below-average facility ratios).
- Static HTML, CSS, JavaScript, and local Leaflet. No build step; data is fetched from GeoJSON/CSV and requires an HTTP server.
- All statistics and data must remain accurate. Copy can be condensed and reorganized; detailed method, definitions, limitations, the full table, and downloads move behind on-demand disclosure. The `qgis2web_.../` export is out of scope.
- Must remain responsive down to small phones and keep keyboard/screen-reader access to districts, charts, priority bars, and controls.

## Brand Commitments

The name **Semarang Sehat** and the report title stay. Language is Indonesian, direct and factual, never promotional. Data attribution (BPS Kota Semarang, OpenStreetMap/ODbL, QGIS) must stay visible. The redesign must read as a credible spatial briefing, not a marketing page or an admin dashboard.

## Evidence on Hand

- `data/kecamatan.geojson`, `data/faskes.geojson`, `data/cakupan.geojson`, and `data/statistik-kecamatan.csv`.
- 16 kecamatan, 1.722.421 residents, 259 mapped facilities (216 klinik, 40 rumah sakit, 3 praktik dokter), 59.9% of city area within 1 km of a facility, an estimated 503.902 residents (29.3%) outside that coverage.
- Findings: Semarang Timur 11.894 vs Tugu 1.640 jiwa/km²; Mijen 0.83 facilities per 10.000; Tembalang 54% coverage.
- Article Table 4: density and coverage classes, uncovered area, spatial/ratio estimates, need, and priority rank for each kecamatan; city total 122 additional facility units. Tembalang is priority 1 with an estimated 18 units; Semarang Selatan and Semarang Tengah need none.
- No testimonials, partner logos, or commercial claims exist; none may be invented.

## Product Principles

1. Map first, never a scroll trap: the map is the lead evidence and should dominate the first viewport, inset inside a narrow scroll gutter so the page stays scrollable outside the canvas.
2. To the point: every paragraph earns its place; redundant explanation is cut or moved to optional detail.
3. Progressive disclosure: the main finding is immediate, while method, limits, and full data are one click away—never hidden as a disclaimer.
4. One dataset, several readings: map, charts, and table must agree.
5. Presentation-first and readable on a phone; keep the Semarang-specific evidence visible.

## Accessibility & Inclusion

Keyboard access to district selection and sortable table headers, visible focus states, ARIA labels on the map, districts, charts, and priority bars, and `prefers-reduced-motion` support already exist and must be preserved. Contrast must meet WCAG AA at body and chart-label sizes.
