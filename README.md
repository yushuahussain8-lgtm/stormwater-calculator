# Stormwater Storage Calculator

A browser-based civil engineering project that explores how rainfall,
runoff and drainage capacity affect stormwater storage requirements.

## Features

- Calculates runoff rate and total runoff volume.
- Estimates the storage needed for a constant rainfall event.
- Compares required storage with available capacity.
- Calculates overflow and post-storm emptying time.
- Plots stored water during the storm.
- Displays a water balance and model assumptions.

## Run locally

Download or clone this repository and open index.html in a web browser.

## Calculation

Inputs use area in m², rainfall in mm/hour, duration in minutes,
drain discharge in litres/second and storage in m³.

Runoff rate = area × runoff coefficient × rainfall / 3600

Required storage =
max(0, runoff rate − drain discharge) × duration × 60 / 1000

## Worked example

For an area of 1,000 m², a runoff coefficient of 0.8, rainfall of
30 mm/hour lasting 60 minutes and drain discharge of 2 L/s:

- Total runoff = 1,000 × 0.8 × 0.030 = 24 m³.
- Drain discharge during the storm = 2 × 3,600 / 1,000 = 7.2 m³.
- Required storage = 24 − 7.2 = 16.8 m³.
- A 20 m³ tank contains the runoff without overflow.
- A 10 m³ tank produces 6.8 m³ of overflow.

## Assumptions and scope

This educational model uses constant rainfall, immediate runoff,
initially empty storage and a fixed maximum drain discharge.
Actual discharge is limited by available water.

The runoff coefficient represents surface losses. The model excludes
travel time, changing rainfall patterns, water-level-dependent outlet
flow and downstream restrictions.

Results apply to the entered storm and assumptions. Detailed drainage
design requires site-specific data and applicable design criteria.

## Development

Developed as a civil engineering learning project with AI assistance.