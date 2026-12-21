---
name: Semarang Sehat
description: Peta rambu kota untuk membaca kepadatan penduduk dan akses fasilitas kesehatan Kota Semarang.
colors:
  ink: "#0B1F2A"
  ink-soft: "#1B3746"
  paper: "#F6F8F4"
  white: "#FFFFFF"
  surface: "#EDF2EC"
  muted: "#47606D"
  muted-soft: "#526A77"
  rule: "#C9D5CE"
  teal: "#087064"
  teal-bright: "#14A395"
  sky: "#1F7AD6"
  yellow: "#FFC53D"
  coral: "#C23825"
  dark: "#07161F"
  on-dark: "#F6F8F4"
  on-dark-muted: "#B9C8CE"
  border: "#8FA1AA"
  density-100: "#D5EFEA"
  density-200: "#A8DDD4"
  density-300: "#69C4B7"
  density-400: "#1F9E8D"
  density-500: "#0B6B60"
  data-100: "#D9EDFC"
  data-200: "#ACD5F4"
  data-300: "#70B6EC"
  data-400: "#2F8EDB"
  data-500: "#1566B4"
typography:
  display:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(32px, 2.75vw, 38px)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(38px, 4vw, 56px)"
    fontWeight: 400
    lineHeight: 0.96
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(28px, 3vw, 40px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: "-0.005em"
  detail-title:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 0.98
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "15.5px"
    fontWeight: 400
    lineHeight: 1.55
  body-lead:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.55
  body-small:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.55
  body-compact:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "12.5px"
    fontWeight: 400
    lineHeight: 1.55
  caption:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.5
  meta:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.4
  label:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "0.07em"
  figure:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(58px, 5.3vw, 82px)"
    fontWeight: 400
    lineHeight: 0.84
    letterSpacing: "-0.03em"
  moment-figure:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(74px, 8.5vw, 122px)"
    fontWeight: 400
    lineHeight: 0.84
    letterSpacing: "-0.035em"
  stat-value:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "clamp(27px, 2.4vw, 34px)"
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: "-0.02em"
  priority-value:
    fontFamily: "Archivo Black, Arial Black, sans-serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1
  chart-label:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 1.4
  chart-tick:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.4
  district-label:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.05em"
  attribution:
    fontFamily: "Public Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "10px"
    fontWeight: 400
    lineHeight: 1.4
rounded:
  none: "0px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  "2xl": "48px"
  "3xl": "64px"
  wrap: "1280px"
  pad: "clamp(20px, 4vw, 56px)"
  head: "64px"
  section: "clamp(64px, 8vh, 96px)"
components:
  button-primary:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 18px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  nav-link:
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.label}"
    height: "44px"
  metric-tab:
    backgroundColor: "{colors.white}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 13px"
    height: "38px"
  metric-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
  data-tab:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 15px"
    height: "42px"
  data-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
  map-key:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
    padding: "14px"
  map-key-collapsed:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
    padding: "10px 12px"
  detail-panel:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "20px"
  detail-flag:
    backgroundColor: "{colors.coral}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "3px 8px"
  table-header:
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    height: "46px"
---

# Design System: Semarang Sehat

## Overview

**Creative North Star: "Peta Rambu Kota"**

This is a city wayfinding board for a spatial argument. The map is not an illustration beside a report; it is the surface the report stands on. A navy signboard posts the claim, three city figures, and the next action directly over a framed Leaflet map inset in a narrow ink gutter, while direction tabs, a dark map key, and a white district sign behave like map furniture. Below the map, the city route continues in short signs: findings, the human-scale estimate, one data console, and an optional method panel.

The world is built from public-signage logic rather than a survey sheet or dashboard: ink navy (`#0B1F2A`) and deep asphalt (`#07161F`) hold the frame and dark signs, pale fog paper (`#F6F8F4`) and mint pavement (`#EDF2EC`) carry the light ground, route teal and data sky carry health data, wayfinding yellow (`#FFC53D`) marks action and focus, and coral (`#C23825`) is reserved for priority. Archivo Black gives headlines and figures the compressed, heavy confidence of sign lettering; Public Sans keeps directions, captions, controls, and prose plain and readable. Everything is square, flat, and direct.

**Key Characteristics:**
- Framed map filling the first viewport below the header, inset in a 12px signboard gutter, with a compact 340px thesis signboard.
- Ink navy and fog paper grounds; teal and sky carry data, yellow directs action, coral marks priority.
- Archivo Black headlines and figures paired with Public Sans reading and control text.
- Sharp 0px corners, flat in-flow sections, and offset shadows only on floating map furniture.
- Mobile keeps the map framed and clears it by collapsing the legend to a single "Legenda" chip.

## Colors

The palette is municipal signage under daylight: ink navy signs, pale fog-paper ground, teal and sky data, and two high-intent accents.

### Primary
- **Route Teal** (`#087064`): the signal color for data emphasis, links, active chart states, priority-bar ratio segments, and focus rings on light grounds.
- **Signal Teal** (`#14A395`): the lighter teal used for map-key group labels on ink navy and the detail-flag system; it holds 5.39:1 against ink navy.
- **Wayfinding Yellow** (`#FFC53D`): the action color. It fills the primary button, marks active and focus states on dark grounds, carries the estimate and dot-grid highlight, and marks the active indicator tab text.

### Secondary
- **Data Sky** (`#1F7AD6`): facility and coverage data in maps, bars, table coverage fills, and sky legend blocks.
- **Priority Coral** (`#C23825`): priority 1–4 flags, the detail flag, the priority dot, gap quadrants, and the dashed buffer overlay. It never fills a whole section or acts as a general accent.
- **Choropleth Ramps:** Density uses five derived teal steps (`#D5EFEA` → `#0B6B60`); Fasilitas per 10.000 and Cakupan 1 km share five derived sky steps (`#D9EDFC` → `#1566B4`).

### Neutral
- **Fog Paper** (`#F6F8F4`): the page ground, findings, and method background.
- **Mint Pavement** (`#EDF2EC`): the data-console band and map bed.
- **Harbor Ink** (`#0B1F2A`): primary text, map outlines, the header, the briefing sign, the map key, and the estimate band.
- **Night Asphalt** (`#07161F`): the footer ground.
- **Sign White** (`#FFFFFF`): map text, detail sign paper, metric and data tab grounds, and the white button hover.
- **Slate Copy** (`#47606D`): running secondary text on paper, surface, and white; 5.86:1 or better on all three grounds.
- **Fog Slate** (`#526A77`): quieter metadata, hints, and chart ticks.
- **Curb Rule** (`#C9D5CE`): table row dividers, definition dividers, and chart grid references.
- **Map Boundary** (`#8FA1AA`): base district borders until a district is selected or hovered.
- **Sign Subtext** (`#B9C8CE`): on-dark captions and secondary text on ink navy and night asphalt.

### Named Rules

**The Map-First Rule.** The map is the lead evidence and leads the first viewport inside a narrow scroll gutter; never shrink it into a card beside long copy, push it below a separate introductory block on desktop, or let it fill the viewport edge to edge where page scrolling becomes impossible outside the canvas.

**The Wayfinding Colour Rule.** Yellow is reserved for action, active indicator, focus on dark grounds, and the estimate highlight. Coral is reserved for priority and status. Teal and sky belong to data. If yellow or coral starts filling large decorative areas, the signage hierarchy is lost.

**The Flat Ground Rule.** In-flow sections sit flat on paper or mint pavement. Depth appears only on furniture floating over the map or on the briefing sign.

## Typography

**Display Font:** Archivo Black (with Arial Black, sans-serif)
**Body and Label Font:** Public Sans (with Helvetica Neue, Arial, sans-serif)

**Character:** Archivo Black supplies the heavy, tight, public-sign voice for the headline, section titles, and data figures. Public Sans supplies plain directions: it sets every control, caption, paragraph, table cell, chart label, and map label so information stays legible at small sizes. No serif reading face and no condensed reporting face remain.

### Hierarchy
- **Display** (400, `clamp(32px, 2.75vw, 38px)`, 0.95, -0.025em): the three-line hero thesis inside the compact navy briefing sign.
- **Headline** (400, `clamp(38px, 4vw, 56px)`, 0.96, -0.03em): section titles in sentence case.
- **Figure** (400, `clamp(58px, 5.3vw, 82px)`, 0.84): the three finding numbers. The estimate scales up to `clamp(74px, 8.5vw, 122px)`.
- **Detail Title** (400, 28px, 0.98): the selected kecamatan name on the white detail sign.
- **Stat Value** (400, `clamp(27px, 2.4vw, 34px)`, 0.9): the three hero figures and priority values at 20px.
- **Body** (400, 15.5px, 1.55): general prose, with lead copy at 14px and compact captions at 12–13px. Reading measures stay at or below 68ch.
- **Label** (700, 11px+, 0.07–0.09em, uppercase): navigation, buttons, tabs, map key, table headers, dates, and small metadata. Functional labels never drop below 11px.

### Named Rules

**The Sign Headline Rule.** Archivo Black belongs to headlines, figures, and the brand only. Never set paragraphs or control labels in it.

**The Plain Directions Rule.** Public Sans carries every functional label, paragraph, table cell, chart tick, and map label. Keep functional UI text at 11px or larger and hold contrast at WCAG AA.

**The Reading Measure Rule.** Prose columns stay between 46 and 68 characters; tables and charts may use the full data width instead.

## Layout

The page uses a 1280px content wrap with a fluid `clamp(20px, 4vw, 56px)` gutter, while the header, map stage, and dark bands run edge to edge. The fixed 64px navy header uses a 16–24px edge inset (20px plus on small screens) so brand and navigation align with the map signboard rather than the centered prose wrap.

The first desktop viewport is a framed map stage that exactly fills the screen below the header: `.hero` is `calc(100svh - var(--head))` tall (minimum 520px) and pads 12px on ink navy so the map sits inside a visible scroll gutter, with `.map-frame` flexing to fill the remaining height inside a 1px `--rule` border. The next section starts exactly at the fold, so nothing from it leaks into the hero. A wheel or gesture over the 12px gutter, header, or floating signs scrolls the page normally, while the wheel over the map canvas still zooms the map. A compact 340px navy briefing sign sits 24px from the top and left (12px inside the map edge); the white metric rail floats at top right and the dark map key at bottom right. The selected-district sign replaces the key at bottom right. Below the fold, sections flow in a single column at `clamp(64px, 8vh, 96px)` vertical padding: a three-column findings row, a full-bleed ink estimate band, the mint data console with tabbed figures and table, the optional method details, and the night footer.

At 1180px the briefing sign narrows to 328px (20px from the hero edge), its headline drops to 34px, and the map hint hides while the 12px gutter stays. At 980px the navigation collapses into the mobile menu and the hero stacks on fog paper while keeping `height: calc(100svh - var(--head))` (minimum 620px): the briefing sign becomes a static full-width ink block, and the framed map flexes to fill the remaining height above 12px paper margins and a 12px bottom gutter (minimum 300px). At 760px the header becomes 58px, the briefing tightens to `var(--pad)`, the legend starts collapsed as a "Legenda" chip, the findings become stacked rows, the data tabs become a 2×2 grid, tables scroll horizontally at 720px minimum width, and the method/download grids stack. A 420px breakpoint trims hero stat sizes, and a 360px breakpoint tightens map margins to 10px and indicator-tab padding so all three indicator tabs stay visible at 320px.

## Elevation & Depth

The system is flat by default: sections separate by tonal grounds, spacing, and type weight. Depth appears only on elements that float over the map or over content: the briefing signboard, the metric rail, the map key, the district detail sign, zoom controls, tooltips, the mobile legend chip, and transient error or loading notices. Every floating shadow uses ink-navy-tinted soft blur with a downward offset; no zero-offset halos, no glass blur, and no shadow on an in-flow section.

### Shadow Vocabulary
- **Signboard** (`box-shadow: 0 20px 52px rgba(11, 31, 42, .28)`): desktop briefing sign floating over the map.
- **Map Key** (`box-shadow: 0 16px 38px rgba(11, 31, 42, .24)`): desktop map key at bottom right.
- **Detail Sign** (`box-shadow: 0 18px 44px rgba(11, 31, 42, .25)`): selected-district sign.
- **Metric Rail** (`box-shadow: 0 10px 28px rgba(11, 31, 42, .16)`): indicator tabs at top right.
- **Map Control** (`box-shadow: 0 8px 20px rgba(11, 31, 42, .16)`): zoom buttons and Leaflet tooltips; `.2` opacity for chart tooltip and Leaflet tooltip.
- **Legend Chip** (`box-shadow: 0 8px 20px rgba(11, 31, 42, .24)`): collapsed mobile "Legenda" sign and mobile menu item states.
- **Notice** (`box-shadow: 0 10px 26px rgba(11, 31, 42, .18)`): map error and no-script notices; touch hint uses `0 6px 18px rgba(11, 31, 42, .12)`.

### Named Rules

**The Sign-Only Shadow Rule.** If it lies in the page flow, it is flat. Only signage or controls floating over the map or chart receive a shadow, and that shadow always carries a downward offset and soft blur.

## Shapes

Every surface is square: 0px border radius on buttons, tabs, signs, panels, table bars, checkboxes, and map controls. The recurring forms are the rectangular sign panel, 1–2px horizontal rules on the table and method summary, the 4px yellow top edge on the district sign, 6–9px square registration markers and CSS-border arrows/chevrons, and 15–16px square checkboxes. Circles appear only as data: 100 dot-grid circles, chart points, clinic markers, and the facility legend key. The hospital marker is a white medical cross with ink stroke; the doctor marker is a small ink-outlined diamond; the buffer is a 2px dashed coral line with 14% fill. No pills, rounded cards, or soft decorative blobs exist.

## Components

### Header and Navigation
- **Style:** fixed 64px navy bar (58px on phones) with a 22×26px sharp pin mark and a yellow cross; brand set in Archivo Black uppercase 21px with `Sehat` in yellow. Desktop links are Public Sans 12px/600 uppercase with a 6px square that fills yellow for active/hover; focus outline is yellow.
- **Mobile:** below 980px, desktop links are replaced by a `<details>` menu. Its summary reads "Menu" (or "Tutup" when open) with a CSS two-line icon; the open navigation is a fixed full-height ink sheet with 32px Archivo Black uppercase links.

### Briefing Sign (`hero-brief`)
- **Shape:** 340px wide (328px at 1180px), 24px padding (22px at 1180px), ink navy ground, square corners, signboard shadow, 24px from top and left over the map so the map remains the dominant surface.
- **Content:** three-line Archivo Black display headline (`clamp(32px, 2.75vw, 38px)`), one short Public Sans 14px context line in `on-dark-muted`, a three-column stat row on a `1.12fr .74fr 1.14fr` grid with 11px uppercase labels and Archivo Black values, and the yellow "Baca temuan" button beside the "Metode & data" text link.
- **Mobile:** becomes a static full-width ink block above the map with `var(--pad)` padding; labels and values keep the same alignment and wrap rules.

### Primary Button and Links
- **Primary Button:** square, no radius, yellow ground, ink uppercase 11px/700 Public Sans, 44px height, 18px side padding, CSS chevron after. Hover swaps to Sign White with ink text and nudges the chevron; focus outline is yellow on dark grounds and teal on light grounds.
- **Secondary Link:** underlined text link or uppercase label with growing yellow underline (`.link-arrow`); text-link actions ("Lihat di peta") are teal uppercase 11px with a CSS diagonal arrow that nudges on hover.

### Map Stage and Indicator Rail
- **Stage:** `.hero` fills the viewport below the header (`calc(100svh - var(--head))`, min 520px desktop / 620px stacked) and holds a 12px ink navy gutter at desktop and a 12px fog-paper gutter on stacked layouts, so the framed map never touches the viewport edge and the next section never leaks into the hero. The map flexes to fill the stage above the gutter and carries a 1px `--rule` border. Wheel over the gutter or header scrolls the page; wheel inside `#map` still zooms the map. Tile layer is greyscale (`grayscale(.9) contrast(.94) brightness(1.04)`); districts render at 0.86–0.94 fill opacity with 0.8px `#8FA1AA` borders; hover/selected switches to `#0B1F2A` outline at 1.6–2.2px.
- **Indicator Rail:** white square rail 20px from top/right with three `.metric-tab` buttons; active tab uses ink ground and yellow text. Hides the hint below 1180px; on phones the rail spans 10px margins with 11px tabs, and below 360px tightens padding so all three remain visible.
- **Overlays:** Buffer 1 km is a dashed coral layer; labels use 11px uppercase Public Sans with paper text-shadow; Leaflet attribution sits bottom-left at 10px; zoom controls are white 36px squares (42px on phones).
- **Default state:** Semarang Timur is outlined on load. Instrument switching re-colors districts, updates the legend ramp/range/note, and keeps selection.

### Map Key and Detail Sign
- **Map Key:** dark ink square, 248px wide (238px at 1180px), 14px padding, 16px offset shadow, bottom-right 20px. Header shows an 11px uppercase title with yellow square and a "Sembunyikan" toggle; body carries a 5-step 8px ramp, min/max row, note, and checkboxes for Rumah sakit/Klinik/Praktik dokter and Buffer 1 km/Nama. Collapses to a compact "Legenda" button via `is-collapsed`.
- **Mobile key:** starts collapsed as a compact dark "Legenda" chip at bottom-left of the map; expanding opens a full-width dark key above the attribution with only the ramp and layer checks. When a district detail opens, the key hides.
- **Detail Sign:** white square, 322px wide, 20px padding, yellow 4px top edge, 18px shadow, bottom-right 20px; Archivo Black 28px name, coral "Perlu perhatian" flag when priority, uppercase class line, 2-column stat grid (11px labels, 17px values), breakdown, and note. Escape/click close resets selection. On phones it spans the map width minus 20px at bottom, max-height 68–72%, scrolls internally, and its close target is 44px.

### Findings and Moment
- **Findings:** three columns on fog paper, each with an Archivo Black figure 58–82px, coral unit suffix, 17–20px bold heading, 13.5px muted line, and teal "Lihat di peta" action. On phones each finding becomes a two-column row with a 98px figure column (84px under 420px).
- **Moment:** full-bleed ink band; estimate in yellow Archivo Black `clamp(74px, 8.5vw, 122px)`, 23–34px Public Sans sentence in `on-dark`, muted note, and a 10×10 circle grid where 29 dots animate to yellow with an 18ms stagger when scrolled into view. The count animates to 500. Reduced motion shows final values immediately.

### Data Console
- **Tabs:** white square buttons with 1.5px ink border and 11px uppercase labels; active tab is ink with yellow text. On phones they form a 2×2 grid. Arrow keys, Home, End move between tabs; only one panel is visible.
- **Priority Bars:** 16 ranked rows; each row is a button with rank, kecamatan name, stacked sky/teal bar scaled to the 18-unit maximum, and Archivo Black value. Ranks 1–4 show a coral square and coral rank. Zero-need rows sit muted with "Tidak memerlukan tambahan".
- **Charts:** SVG on a transparent mint ground, axes and grid in ink/muted/rule, points sized by population; priority points are coral; high-density low-coverage quadrant in gap chart uses the empty-cell yellow tint (#FFC53D at 35% opacity) and is labelled "Tidak ada kecamatan". Every point is a keyboard-focusable button with tooltip; chart tip is ink with white text.
- **Table:** full-width with 11px uppercase sortable headers, 42px rows, coral-tinted priority rows, sky coverage tracks, and 2px ink top/bottom rules; footer totals 1.722.421 residents, 259 facilities, 60% coverage, 122 additional units. Header buttons expose `aria-sort` and sort all columns. On phones the table scrolls horizontally inside its wrapper while the page does not overflow.

### Method Disclosure and Footer
- **Method:** details/summary panel between 2px ink rules; summary row holds the title, a right-aligned "Buka detail"/"Tutup detail" hint, and a CSS chevron; navigating to `#metode` opens it. Body holds a two-column definitions and sources/limits grid, plus a four-item download list with teal format tags. On phones it stacks to one column.
- **Footer:** night asphalt ground, Archivo Black uppercase brand with yellow `Sehat`, report title, navigation links, attribution to OpenStreetMap contributors, BPS Kota Semarang, QGIS, and Leaflet, and a "Kembali ke atas" link. Focus outlines are yellow.

## Do's and Don'ts

### Do:
- **Do** let the framed map fill the first viewport below the header inside its 12px scroll gutter, keeping the briefing sign compact (340px, three-line headline, one-line context) and the indicator rail, key, and detail sign as floating wayfinding furniture.
- **Do** keep Archivo Black for display, headlines, and figures and Public Sans for every reading, control, caption, and chart label at 11px or larger.
- **Do** keep 0px corners and flat in-flow sections; reserve downward-offset soft shadows for map furniture, signs, and tooltips.
- **Do** reserve yellow for primary action, active indicator, focus on dark grounds, and the estimate highlight; reserve coral for priority and status; let teal and sky carry data.
- **Do** let the map fill the remaining phone viewport height inside its frame, start the legend collapsed there, and preserve the 2×2 mobile data tabs.
- **Do** preserve tabular numerals, WCAG AA contrast, keyboard access to districts/tabs/sort buttons, `prefers-reduced-motion`, and truthful numbers/limitations/downloads.

### Don't:
- **Don't** return to the old Clinical Trust survey-sheet world: no `#0F766E`/`#0284C7`/`#F8FAFC` slate-clinical palette, no Barlow Condensed/Literata, no map neatline, paper mat, plate caption, or field-note annotation.
- **Don't** shrink the map into a small card beside long copy, add a separate introductory hero above it on desktop, or let the map fill the viewport edge to edge without a scroll gutter.
- **Don't** add rounded corners, pill buttons, dashboard card grids, gradients, gradient text, glass blur, or decorative hairlines.
- **Don't** use yellow or coral for body copy or large decorative fills, and don't add kickers or eyebrows above headings.
- **Don't** use Unicode glyphs or emoji as icons; arrows, chevrons, and markers are CSS borders or authored SVG.
- **Don't** set paragraphs in Archivo Black, drop functional labels below 11px, or fabricate, round away, or hide data and method limits.
