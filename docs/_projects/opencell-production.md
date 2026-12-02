---
title: OpenCell Production
summary: Factory-level techno-economic model of battery cell manufacturing, from cell design to material flow, machine count and cost per process step.
period: 2026 – Present
tags: [Python, Simulation, Graph solver, Energy systems]
link: https://dash.steerproject.org/steer-portal/projects/49fff311-a464-4dbf-b352-9e6fe60a7ab4
icon: code
featured: true
order: 3
---

Part of my work as a Visiting Researcher at Stanford University, within the STEER **Energy Systems**
program. Full project description is on the
[STEER portal](https://dash.steerproject.org/steer-portal/projects/49fff311-a464-4dbf-b352-9e6fe60a7ab4).

## The problem

Materials are only part of what a battery cell costs. Electrode coating, drying, dry-room assembly
and formation all need capital, energy, labour and floor area, and scrap adds cost at every step.
To see how manufacturing drives cell cost, a model has to connect each process step to the cell it
produces.

## What it does

Starting from a cell design, OpenCell Production builds the production chain backward from the
finished cell to raw materials. Each process (mixing, coating, calendering, slitting, winding or
stacking, formation) runs on a machine with a given throughput, yield, power and labour. The
model then calculates:

1. Material flow through each process, including scrap.
2. The number of machines each process needs for the target production volume.
3. The capital, energy, labour, floor-area and material cost of each process and of the whole plant.

Changing the cell design immediately changes the material flow, machine count and cost at every step.

## My contribution

- Building the Python modeling platform for material flow, machine sizing and gigafactory cost.
- Redesigned the core model as a **graph-based solver**, cutting simulation time from over
  600 ms to under 20 ms (**30× faster**).
