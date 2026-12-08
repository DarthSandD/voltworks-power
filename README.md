# VoltWorks Power

<p align="center">
  <img src="docs/assets/voltworks-power-hero.webp" alt="VoltWorks Power banner">
</p>

Live site: https://voltworks-power.pages.dev/ (GitHub Pages, serves `index.html`).

VoltWorks Power is a single-file electrical calculator suite for power-systems engineers: system base (per-unit), feeder voltage drop, transformer sizing and fault level, LV cable sizing, short-circuit at bus, design-standard selector (IEC / ANSI / IEEE), Newton-Raphson power flow, motor-starting voltage dip, cable short-circuit withstand, power-factor correction, arc-flash hazard (IEEE 1584-2018), a live load-study slider, an SLD canvas builder, a 3D substation viewer (with a live 3D mirror of the SLD canvas and per-card mini 3D previews), and a generated engineering report. No build step, no backend. The only external load is the Three.js CDN for the 3D views; if it is blocked, the 3D panels show a fallback message and everything else keeps working.

Every section has a collapsible **"How this works"** panel: a plain-English explanation, a step-by-step guide, a table defining each input, rules of thumb, and a **one-click worked example** that fills the inputs and runs the calculation. A header **"Explain everything"** button opens them all, and a **Glossary** modal defines every technical term.

## Design system

- **Colour is semantic, not decorative:** one primary accent (**blue** `#4c8dff` dark / `#2563eb` light) for brand, actions and focus. **Amber = caution**, **red = danger**, **green = pass** are reserved strictly for meaning, never used as decoration, so a warning never looks like a logo.
- **Dual themes, both first-class:** dark and light each define their own full token set. Canvas and SVG colours are read from the CSS variables at runtime, so the SLD and live-study chart re-theme correctly.
- **Accessibility:** all 17 text/background pairs meet **WCAG AA (4.5:1 or better)**; focus-visible rings on every interactive element; `prefers-reduced-motion` respected; button labels stay legible on accent fills in both themes.

## Modules

| # | Module | What it does |
|---|--------|--------------|
| 01 | **Power Systems** | Per-unit base, feeder VD, transformer sizing + fault level, LV cable sizing, short-circuit at bus |
| 02 | **Power Flow** | Newton-Raphson AC load flow: bus Vm/angles, branch flows, losses, loading. Slack/PV/PQ buses; add/remove buses + branches |
| 03 | **Motor Starting** | Locked-rotor inrush + PCC voltage dip (impedance divider, IEC 60034-12). Compares DOL / star-delta / soft-starter / VFD |
| 04 | **Cable SC Withstand** | Adiabatic `k²S² ≥ I²t` (IEC 60364-4-43): minimum area + max clearing time |
| 05 | **PF Correction** | Capacitor sizing `Q = P(tanφ₁−tanφ₂)`, before/after kVA · kVar · current |
| 06 | **Arc Flash** | Incident energy + arc-flash boundary, IEEE 1584-2018 empirical model: arcing current (full + reduced case), enclosure size correction, NFPA 70E PPE category. Equipment presets; 208 V–15 kV |
| 07 | **Network Analysis** | Bus results, branch flows, short-circuit, compliance and dispatch tables |
| 08 | **SLD Builder** | Zero-mode editor: click a component to add it (auto-wired to the selection), drag the dots to connect, drag to move, Tidy up to auto-arrange. Real IEC/ANSI symbols, undo/redo, zoom/pan/fit, properties panel, auto-tagging, SVG + PNG export |
| 09 | **3D Substation Viewer** | Whole substation in 3D: grid infeed, gantry, breaker, 11 kV bus, transformer, LV switchgear, capacitor bank, motor and loads. Live loading colours, power-flow particles and the arc-flash zone. Source switch: Calculators or SLD diagram. True scale (1 unit = 1 m) |
| 10 | **Engineering Report** | Collects every module's latest result into one printable report |

## Worked examples

Each section's worked example is pre-loaded with realistic values and calculated immediately: Power Systems (500 kW / 250 m / 1000 kVA), Motor Start (75 kW on 25 kA), Cable SC (25 kA, 0.2 s, 70 mm² Cu/XLPE), PF (500 kW 0.75 to 0.95), Arc Flash (IEEE Annex D LV case), Power Flow (4-bus demo), SLD (ready-made generator to breaker to bus to transformer to bus to motor and load diagram).

## Input persistence

Every input (numbers, selects, the load slider) autosaves to the site's own `localStorage` (key `voltworks-power-v1`, debounced 300ms) and restores before the first calculation on every load. Refresh-safe, no account, no backend. The Reset button in the header clears saved state back to defaults. The SLD canvas autosaves separately (`voltworks-sld-v1`) and the load-flow network too (`voltworks-flow-v1`).

## SLD editor (zero-mode, built for ease)

No modes. The old Place / Wire / Operate switch is gone; everything is direct manipulation:

- **Click a component** in the left palette and it drops on the canvas *and* wires itself to whatever is selected, so Generator, Breaker, Busbar, Transformer, Motor builds a whole feeder in five clicks.
- **Drag a component** from the palette straight onto the canvas to place it exactly. **Drag a dot** onto another symbol to connect by hand; it snaps to the nearest connection point, with a dashed preview and a lit target port before you release.
- **Drag a symbol** to move it. It snaps to the 20 px grid and shows dashed alignment guides when it lines up with a neighbour. Shift-click or drag a box on empty space to multi-select, then move or delete the group.
- **Double-click** a breaker to open/close it, or a load/motor to step its loading (50 to 150%). The same actions appear as buttons in a context bar above the canvas.
- **Unlimited canvas:** pan with the Pan tool, Space-drag, middle-drag or right-drag; nudge with the arrow keys; zoom from 8% to 400%. The grid is drawn in world space and keeps extending as you zoom out.
- **Templates:** Simple feeder, 11 kV substation, Motor starter, one click to load a finished, wired diagram. **Tidy up** auto-arranges the whole diagram left to right.
- **Properties panel:** edit tag, name, rating (kVA/kV), transformer %Z and breaker state; tags auto-number per type (G1, B2, BUS1, T1 ...).
- **Undo/redo** 60-deep (Ctrl+Z / Ctrl+Y); Ctrl+D duplicates; Del deletes; Esc clears.
- **Export:** SVG (vector, for CAD) or PNG (2x raster, for reports), both cropped to the drawing's own bounds.

## Verification

- **Load flow** validated against `pandapower` (Newton-Raphson): bus Vm, angles and total losses match to 4 decimal places on the demo network.
- **Arc flash** validated against the `liaungyip/arcflash` IEEE 1584-2018 reference implementation on both Annex D worked examples (MV 4.16 kV and LV 480 V): arcing current, incident energy and arc-flash boundary match to 4 decimal places for both the full and reduced-current cases.
- Transformer fault current, cable SC withstand and PF sizing checked against hand-computed values.

## Fault-current convention

- **Transformer card** reports the un-factored symmetrical LV fault current: `Isc = kVA / (√3 · Vsec · (%Z/100))`.
- **Short-circuit card** applies the IEC 60909 voltage factor `c = 1.10` (`Ik″ = c · Isc`) plus peak `Ip ≈ 2.55 · Ik″` (κ = 1.8, LV). Under ANSI it reports symmetrical `Ik` plus momentary duty `×1.15`.
- The two cards therefore differ by the `c` factor by design (e.g. 28.87 kA un-factored vs 31.75 kA IEC for 1000 kVA / 5% / 0.4 kV).

## Deploy

Local `main` pushes to remote `main` (`git push origin main`). Pages rebuilds in about 1-2 min. Verify live with: `curl -s https://voltworks-power.pages.dev/ | grep -c vwRestore` (expect 2).

## Recent work

- **3D Substation Viewer** added as the 10th section, with the Three.js CDN fallback. MIT LICENSE added.
- **SLD movement tools and a true infinite grid:** the grid now derives from the view transform (it used to fall back to a fixed 800x440 box), plus Pan tool, Space/middle/right-drag, and arrow-key nudge.
- **SLD usability pass:** unlimited canvas, connection snapping within about 42 px, alignment guides, content-cropped SVG/PNG export.
- **SLD builder made easy (zero-mode redesign):** mode switch removed; click-to-add-and-wire, drag-to-place, drag-dot-to-connect, context action bar, empty-state card, one-click templates, Tidy up auto-layout, per-type auto-tagging, Ctrl+D duplicate.
- **SLD builder rebuilt to ETAP grade:** real IEC/ANSI symbol glyphs, orthogonal auto-routed wires with live ghost preview, grid + snap, multi-select, 60-step undo/redo, wheel zoom to cursor, properties panel, automatic tagging, SVG + PNG export.
- **Design system and UI refresh:** one semantic accent, dual light+dark token sets, WCAG AA verified (17/17 pairs), focus-visible rings, reduced-motion support, themed scrollbars.
- **Beginner-friendly layer:** "How this works" panels on all 10 sections, one-click worked examples, "Explain everything" toggle, Glossary modal, ready-made SLD demo.
- **Arc Flash (IEEE 1584-2018):** arcing current (full + reduced), enclosure size correction, incident energy, arc-flash boundary, NFPA 70E PPE category, equipment presets. Validated against the reference implementation on the IEEE Annex D MV and LV examples.
- **Modules added:** Power Flow (Newton-Raphson), Motor Starting, Cable SC Withstand, PF Correction. Load flow verified against `pandapower`.
- **Correctness pass:** transformer fault current now derives from the transformer's own kVA/%Z/secondary kV (it was using the 100 MVA system base, about 3.6x too high); report generation no longer throws under the default IEC fault standard; SLD canvas persists across refresh.
