---
name: Linework Race Lab
description: A live pit-wall view of a population learning to drive.
colors:
  ink: "#e6e9df"
  muted: "#9da69b"
  dim: "#69746c"
  field: "#111717"
  field-inset: "#101b19"
  panel: "#171f1e"
  panel-raised: "#1c2624"
  rule: "#34403b"
  track-groove: "#303b36"
  acid: "#d3ef67"
  orange: "#f07b4f"
  cyan: "#87c8ba"
typography:
  display:
    fontFamily: "DIN Alternate, Arial Narrow, Avenir Next, sans-serif"
    fontSize: "clamp(28px, 3.2vw, 46px)"
    fontWeight: 650
    lineHeight: 1.04
    letterSpacing: "-0.045em"
  display-compact:
    fontFamily: "DIN Alternate, Arial Narrow, Avenir Next, sans-serif"
    fontSize: "clamp(28px, 8vw, 36px)"
    fontWeight: 650
    lineHeight: 1.04
    letterSpacing: "-0.045em"
  wordmark:
    fontFamily: "Avenir Next, Avenir, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 750
  body:
    fontFamily: "Avenir Next, Avenir, Segoe UI, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.45
  intro-copy:
    fontFamily: "Avenir Next, Avenir, Segoe UI, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.65
  supporting-copy:
    fontFamily: "Avenir Next, Avenir, Segoe UI, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.6
  telemetry:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "9px"
    fontWeight: 400
    letterSpacing: "0.11em"
  telemetry-small:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "8px"
    fontWeight: 400
    letterSpacing: "0.07em"
  telemetry-title:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "10px"
    fontWeight: 400
    letterSpacing: "0.08em"
  control:
    fontFamily: "Avenir Next, Avenir, Segoe UI, sans-serif"
    fontSize: "11px"
    fontWeight: 650
    letterSpacing: "0.07em"
  metric:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "22px"
    fontWeight: 500
    lineHeight: 1.1
  metric-compact:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "19px"
    fontWeight: 500
    lineHeight: 1.1
  generation:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "45px"
    fontWeight: 500
    lineHeight: 0.9
  generation-compact:
    fontFamily: "SFMono-Regular, Consolas, Liberation Mono, monospace"
    fontSize: "38px"
    fontWeight: 500
    lineHeight: 0.9
rounded:
  none: "0px"
spacing:
  compact: "8px"
  base: "16px"
  section: "24px"
components:
  run-button:
    backgroundColor: "rgba(211, 239, 103, .08)"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 12px"
    height: "37px"
  speed-button-selected:
    backgroundColor: "{colors.panel-raised}"
    textColor: "{colors.acid}"
    rounded: "{rounded.none}"
    padding: "0 5px"
    height: "27px"
---

## Overview

Linework is a responsive browser experiment staged like a contemporary pit-wall telemetry station. The circuit itself is the primary proof: cars sense its edges, act through evolved neural weights, and are replaced by the top ten percent plus mutated offspring. The interface favors a clear live field, compact telemetry, and precise control labels over decorative dashboard chrome.

## Colors

The scene is a dark test circuit under work lights. Graphite-green (`field`, `field-inset`, `panel`) provides the quiet stage; `panel-raised` marks selected speed. Chalk (`ink`) carries primary copy; muted sage supports labels. Acid lime (`acid`) marks the leading car, progress, and active states. Signal orange (`orange`) marks the population and circuit curbs. Pale teal (`cyan`) identifies the evaluation state. `rule` and `track-groove` provide low-key separations. Canvas and state overlays use low-opacity tints of these roles, not extra accent colors.

## Typography

Use the locally available condensed display stack for the main statement, Avenir for explanatory copy, and a system monospace stack for measured values, controls, and telemetry labels. The display scales from 28–46px on desktop and 28–36px on narrow screens; supporting copy ranges from 11–14px, while compact telemetry ranges from 8–10px. Keep the 8px role for secondary instrument notes only. Labels use compact uppercase tracking; body text stays in sentence case. Numbers use tabular figures where they update.

## Layout

The desktop surface pairs a wide, aspect-preserving circuit stage with a narrower telemetry console. The circuit is the largest object and the control panel remains adjacent. A short introductory statement sits above; the mechanics explanation and session note sit below. The page caps at 1540px and uses 34px gutters, reducing to 22px below 1080px and 12px on narrow screens.

At 820px, the stage and console stack, and the console's readouts form a compact horizontal band. At 560px, the masthead and intro tighten, the readouts return to two columns, and the control group wraps without hiding reset. Keep the 1000:560 plot ratio so the full circuit remains visible as its container narrows.

## Elevation & Depth

Depth is mostly tonal: thin green-gray rules separate the pit console, track bay, and readouts. The track bay alone uses a restrained offset shadow (`0 14px 40px rgba(0, 0, 0, .13)`) to lift the live stage from the field. Avoid glow, glass, and nested floating surfaces.

## Shapes

The system is square-edged and instrument-like: zero-radius panels and controls, one-pixel borders, clipped gridlines, and simple geometric car markers. The plotted circuit is the signature contour. The small skewed Linework mark and angled car silhouettes provide the only recurring slants.

## Components

### Buttons

- **Shape:** square corners, thin green-gray stroke.
- **Primary:** acid-lime outline and restrained tint; uppercase Avenir label and pause/play glyph.
- **Hover / Focus:** primary fills with acid lime on hover; all controls receive a 2px acid focus outline with a 3px offset.
- **Speed:** compact grouped buttons; the active multiplier uses an acid label and dark green selected field.
- **Reset:** quiet text control, orange on hover.

### Cards / Containers

- **Corner Style:** square, with 1px rules.
- **Background:** the circuit stage uses `panel`; the telemetry console uses `panel` over the `field`.
- **Shadow Strategy:** mostly flat; only the stage has a soft offset shadow.
- **Internal Padding:** 14px on the stage, 17–18px on the console, reduced on narrow screens.

### Signature Component

The live circuit canvas uses an authored irregular closed loop with inner and outer boundaries, a dashed centerline, alternating curbs, a start/finish line, and live car markers. The leading car's seven lime rays make the wall-distance inputs visible. The adjacent console reports the generation, active population, best measured distance, lap progress, and completed-generation history.

## Do's and Don'ts

### Do:

- **Do** keep the circuit and pit console as the main event; they show the actual simulation and its state.
- **Do** reserve acid lime for current leaders, progress, and active controls.
- **Do** label measured telemetry in monospace and keep explanations in readable sentence case.
- **Do** let the stage and console stack naturally below 820px.
- **Do** keep the selection and mutation explanation close to the visible simulation.

### Don't:

- **Don't** use a decorative glow, glass panel, or gradient as a substitute for plotted data.
- **Don't** present synthetic live results as a benchmark or guaranteed learning rate.
- **Don't** turn every surface into a card; use spacing and fine rules to group telemetry.
- **Don't** hide pause, speed, or reset when the console collapses for mobile.
