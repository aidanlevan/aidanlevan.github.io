---
layout: post
portfolio: true
order: 6
title: Injection Molding & CNC Process Development
context: ME 270 | Design for Manufacturability lab studies
metric: "3 defect modes"
metric_label: Weld lines, air traps, and pressure imbalance analyzed
description: Applied Autodesk Moldflow and CNC process planning to evaluate manufacturability, tooling choices, and process limitations.
main-image: /portfolio-moldflow-pressure.png
skills:
  - Autodesk Moldflow
  - Injection molding
  - CNC CAM
  - DFM
---

## Injection molding simulation

I analyzed my individual molded-part design in Autodesk Moldflow Insight, including a sprue, runner, and gate. I inspected predicted weld lines, air traps, and pressure imbalance at the end of fill, and evaluated possible changes to geometry, gate placement, and processing parameters.

The pressure map showed a substantial pressure gradient across the part and runner system, suggesting a potential filling risk. I compared time-to-ejection-temperature maps with and without a sprue/runner/gate system. The gate and runner altered the thermal behavior: the complete feed system had a longer maximum predicted time to reach ejection temperature, while the part itself showed a relatively more uniform cooling pattern.

<figure style="margin:24px 0;"><img src="/portfolio-moldflow-cooling.png" alt="Moldflow time-to-ejection-temperature maps with and without runner system; different scales" style="width:100%;max-width:415px;border:1px solid #e5eaf2;border-radius:8px;"><figcaption>Predicted time to ejection temperature for the two model configurations. Note their different color scales.</figcaption></figure>

Our team also compared simulated flow length in a spiral mold against experimental behavior at different injection pressures and temperatures.

## CNC machining process planning

In a separate lab, I developed CAM toolpaths for an assigned component, including roughing, re-roughing, contouring, and horizontal finishing. The combined estimated toolpath time was 19 minutes 34 seconds. I assessed material removal, feed and spindle speed, non-cutting moves, and the tradeoff between machining time and finish quality.

## Takeaways

These studies connected part geometry and process settings to manufacturability. Predicted injection molding changes and simulated machining times were engineering study results rather than verified production improvements.
