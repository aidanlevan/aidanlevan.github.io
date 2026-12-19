---
layout: post
portfolio: true
order: 4
title: Pedal-Actuated Lap Steel Guitar
context: TAM 252 | Spring 2026 team design project
metric: "102 cents"
metric_label: Measured pitch bend vs. 100-cent target
description: Designed and tested a mechanical foot-pedal pitch actuator that met a one-semitone target as part of a team design project.
main-image: /portfolio-guitar-bender.png
skills:
  - Mechanical design
  - String mechanics
  - Prototyping
  - Experimental testing
---

## Objective

Design a foot-actuated mechanism for a single-string lap steel guitar that raises pitch by one semitone (100 cents ±6 cents).

## Design and engineering approach

Our team developed a Bowden cable foot-pedal mechanism and a custom 3D-printed PETG-CF actuator. We modeled string tension, elongation, and pedal kinematics to estimate the required displacement of approximately 6 mm.

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:16px;margin:24px 0;">
  <figure style="margin:0;"><img src="/portfolio-guitar-cad.png" alt="CAD model of the pedal and cable anchor" style="width:100%;height:260px;object-fit:contain;border:1px solid #e5eaf2;border-radius:8px;"><figcaption>Pedal assembly CAD model.</figcaption></figure>
  <figure style="margin:0;"><img src="/portfolio-guitar-pedal.png" alt="Assembled pedal, 3D-printed cage and Bowden cable" style="width:100%;height:260px;object-fit:contain;border:1px solid #e5eaf2;border-radius:8px;"><figcaption>Fabricated kick-pedal assembly.</figcaption></figure>
</div>

## Testing and results

| Test measurement | Result |
|---|---|
| Initial frequency | 206.6 Hz |
| Actuated frequency | 219.2 Hz |
| Released frequency | 206.7 Hz |
| Measured pitch bend | 102 cents |
| Mechanism cost | $51 |

The team achieved the pitch target within tolerance. The mechanism also returned close to its initial frequency after release.

## Iteration

Testing identified opportunities to improve the rigidity of the clamp fixture and wire retention. A more robust mounting system and finer adjustment would improve repeatability.

*Team project; figures from our TAM 252 final report.*
