---
layout: project
type: project
title: "Wind Turbine Blade Design & Testing"
date: 2026-12-14
published: true
image: /assets/images/blade-design-cad.png
imagealt: "CAD model of the tapered wind turbine blade, showing its 5.854-inch span and eight radial stations"
technologies:
  - CAD
  - Aerodynamic modeling
  - Wind tunnel testing
  - Experimental data analysis
summary: "Designed and evaluated a small-scale wind turbine rotor, comparing predicted and measured shaft power across three wind speeds."
---

*MAE 4272 – Fluids and Heat Transfer Laboratory | Cornell University*

*CAD geometry: tapered chord distribution and eight radial stations.*

### Project overview

For our Fluids and Heat Transfer Laboratory course, my team designed, manufactured, and tested a small-scale, three-blade wind turbine rotor to maximize mechanical power at a fixed rotational speed. We aimed to produce approximately 3.0 W at 1,890 RPM while meeting the wind tunnel's geometric, structural, and operating constraints.

### Design process

We selected a NACA 4412 airfoil and developed a tapered blade with eight radial stations, varying the chord and pitch from root to tip. The pitch decreased from 30° to 2.5° to account for changes in relative airflow along the rotating blade. We used CAD and aerodynamic and structural estimates to evaluate the geometry, expected torque, and bending stress before fabrication.

### Testing and results

We tested the rotor at three wind settings, gradually increasing the load on a magnetic particle brake while recording wind speed, torque, and rotational speed. The highest measured power was **0.746 W**; near the design wind condition, the rotor reached **0.522 W at 1,078 RPM**. Although performance fell below our prediction, the blades remained intact and the measured power coefficients were consistently near 0.11 around the peak operating region. The results suggested using airfoil data at lower Reynolds numbers and revising the chord and twist distributions for a redesign.

<figure class="blade-power-figure" style="width: 400px; max-width: 100%; margin: 1.25rem auto 0.75rem;">
  <img class="blade-power-graph" src="{{ '/assets/images/blade-design-power.png' | relative_url }}" alt="Measured shaft power versus rotor speed at three wind settings" width="400" style="display: block; width: 400px !important; max-width: 100% !important; height: auto !important; margin: 0 auto;" />
</figure>

*Wind tunnel results: measured shaft power versus rotational speed. Peak power occurred near 1,100 RPM across the three runs.*

### My contribution

I helped finalize the original CAD design of the turbine blade and focused on interpreting and communicating the experimental results, including comparisons between predicted and measured power, torque, rotational speed, and power coefficient. I also helped document the design's performance limitations and identify potential improvements for a second iteration.
