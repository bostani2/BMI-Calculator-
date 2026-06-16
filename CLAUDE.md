# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-page BMI (Body Mass Index) calculator. Pure static site — no build step, no package manager, no dependencies. The UI text is in Persian/Farsi and the page is RTL (`dir="rtl"`, `lang="fa"`).

## Running / testing

There is no build, lint, or test tooling in this repo. To work on it, just open `index.html` directly in a browser, or serve the directory with any static file server (e.g. `npx serve .`) and reload after edits.

## Architecture

Three files, plain vanilla JS/CSS/HTML (no framework, no modules/bundler):

- `index.html` — static markup for the calculator: unit toggle (metric/imperial), height/weight inputs, calculate button, and a results panel (BMI value, color-coded scale bar, health tips list).
- `script.js` — IIFE that holds a single `state` object (`unit`, `height`, `weight`, `bmi`, `bmiStatus`, `error`) and re-renders the DOM imperatively via `updateUI()` after every state change. Key functions:
  - `setUnit(newUnit)` — switches metric/imperial and resets height/weight/bmi.
  - `calculateBMI()` — parses inputs, computes BMI (`kg/m²` for metric, `lb*703/in²` for imperial), and buckets the result into one of four Farsi status labels (کم‌وزن/طبیعی/اضافه‌وزن/چاق).
  - `updateUI()` — the only place that writes to the DOM; syncs button active-states, input values/unit suffixes, the BMI number/status text, and the scale indicator's width + color based on `state`.
- `styles.css` — all styling, including a `@media (max-width: 991px)` block that stacks the two-column layout (inputs / results) into one column on smaller screens.

There is no routing, no persistence, and no network calls other than loading a Google Font and a few `cdn.builder.io` tip icons — all state lives in memory and resets on page reload or unit switch.
