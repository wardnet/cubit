---
version: alpha
name: cubit
colors:
  primary: "#2563eb"
  background: "#ffffff"
  foreground: "#1a1a1a"
  muted: "#6b7280"
  grid: "#e5e7eb"
  band: "#2563eb26"
  card: "#f9fafb"
  border: "#e5e7eb"
  primary-dark: "#58a6ff"
  background-dark: "#0d1117"
  foreground-dark: "#e6edf3"
  muted-dark: "#8b949e"
  grid-dark: "#21262d"
  band-dark: "#58a6ff2e"
  card-dark: "#161b22"
  border-dark: "#30363d"
typography:
  title:
    fontFamily: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.5
  body:
    fontFamily: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  group-name:
    fontFamily: ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.5
  chart-id:
    fontFamily: ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  tick:
    fontFamily: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.5
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 20px
  xl: 24px
rounded:
  card: 10px
components:
  page:
    backgroundColor: "{colors.background}"
    textColor: "{colors.foreground}"
    typography: "{typography.body}"
  page-dark:
    backgroundColor: "{colors.background-dark}"
    textColor: "{colors.foreground-dark}"
  chart-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.foreground}"
    rounded: "{rounded.card}"
    padding: "{spacing.md}"
  chart-card-dark:
    backgroundColor: "{colors.card-dark}"
    textColor: "{colors.foreground-dark}"
  chart-tick:
    backgroundColor: "{colors.card}"
    textColor: "{colors.muted}"
    typography: "{typography.tick}"
  chart-tick-dark:
    backgroundColor: "{colors.card-dark}"
    textColor: "{colors.muted-dark}"
---

## Overview

The trend dashboard in `web/` is one page of small charts, one per benchmark, read by a person deciding
whether a change made something slower. It is plain, precise and quiet.
The tokens above are the values in `web/src/styles.css`.

## Colors

Each colour is a CSS variable with a light and a dark value, chosen by the reader's system setting.
Tokens ending in `-dark` are the dark values.

- **primary** (`--line`) draws the median line and its points; **band** is the same hue, translucent, for
  the confidence interval. Blue is only for data.
- **foreground** is text; **muted** is secondary text, tick labels and the latest value.
- **background**, **card**, **border** and **grid** are the page, the chart card, its outline and the
  chart's horizontal lines.

## Typography

The reader's system sans-serif for text and its monospace for names from the code: branches, groups and
benchmark ids. Values use tabular figures.

## Layout

A centred column of at most 1200px. Chart cards fill a grid whose columns are at least 360px wide.

## Shapes

A chart sits in a card with a 1px border and rounded corners.

## Components

- **Chart** (`web/src/LineChart.tsx`): the benchmark's name and latest value above a line with its
  confidence band, so a new point can be judged against the noise. The SVG has an accessible label, and
  each point has a tooltip with its commit, value and date.
- **Group**: a collapsible section per benchmark group, open at first, with its name and count. A single
  group is shown as a plain grid.
- **Empty state**: says there is no history yet and how to start one.

## Do's and Don'ts

- Do keep blue for the data: the line, its points and its band.
- Don't use blue for text, borders, buttons or decoration.
- Don't load a font, script or image from another host: the page has to work when opened from disk.
