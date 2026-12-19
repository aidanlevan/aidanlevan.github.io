---
layout: post
portfolio: true
order: 5
title: Digital Manufacturing & Production Optimization
context: ME 451 | Fall 2026 individual coursework
metric: "38 → 32 h"
metric_label: Optimal simulated makespan after mill upgrade
description: Evaluated job-shop scheduling, equipment bottlenecks, and scan-to-CAD inspection in separate computational manufacturing assignments.
main-image: /portfolio-scheduling.png
skills:
  - Python
  - OR-Tools
  - Production planning
  - Dimensional inspection
---

## Job-shop scheduling and machine selection

I modeled a six-job manufacturing schedule across a saw, mill, drill, and grinder using Python and OR-Tools. The objective was to minimize the makespan while respecting machine availability and operation precedence.

I compared four hypothetical equipment upgrades. The mill was the bottleneck, with 38 hours of baseline work; upgrading it reduced the solver-confirmed optimal makespan to 32 hours, a 15.8% reduction under the model assumptions.

| Equipment upgraded | Optimal simulated makespan |
|---|---:|
| Saw | 38 h |
| Mill | 32 h |
| Drill | 38 h |
| Grinder | 38 h |

I also evaluated rush-order deadlines and machine maintenance. A four-hour mill maintenance window raised makespan to 42 hours, identifying the sensitivity of the schedule to bottleneck downtime.

## Scan-to-CAD inspection

In a separate assignment, I worked with a course-provided inspection program to align a simulated scan to its CAD model via iterative closest point (ICP). After 20 iterations, RMS registration error decreased from approximately 0.30 cm to 0.015 cm. I evaluated feature dimensions and deviations against the reference geometry. I used AI assistance in understanding the code, checking calculations, and implementing measurement functions.

<figure style="margin:24px 0;"><img src="/portfolio-inspection.png" alt="Simulated scan points registered to reference CAD part" style="width:100%;max-width:610px;border:1px solid #e5eaf2;border-radius:8px;"><figcaption>Registered point cloud on reference CAD geometry.</figcaption></figure>

*Results are from coursework models, not a deployed factory or physical inspection validation.*
