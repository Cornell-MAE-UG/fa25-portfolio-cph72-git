---
layout: project
title: "MAE 3270 Design Project: Indicating Torque Wrench"
description: "A 3/8 in drive, 600 in-lbf horizontally indicating torque wrench designed for deflection, strength, crack growth and fatigue using MATLAB hand calculations, Ansys Granta materials selection, Autodesk Fusion CAD and Ansys Mechanical FEM."
image: /assets/images/MEPortfolio/3270/StaticFigure43.png
technologies: [MATLAB, Ansys Mechanical, Ansys Granta, Autodesk Fusion]
---

<style>
  h1.project-title, .page-title, h1 { text-align: center; }
  .fig { text-align: center; margin: 20px 0; }
  .fig img { max-width: 100%; height: auto; border: 1px solid #ccc; border-radius: 8px; }
  .fig p { font-style: italic; margin-top: 8px; }
  .milestone-links { display: flex; flex-direction: column; gap: 10px; margin: 15px 0; }
  .milestone-links button { width: fit-content; padding: 8px 14px; border: none; border-radius: 6px; background-color: #3f4a6b; color: white; font-size: 16px; cursor: pointer; }
  .milestone-links button:hover { background-color: #2f3854; }
  .modal { display: none; position: fixed; z-index: 9999; left: 0; top: 0; width: 100%; height: 100%; overflow: hidden; background-color: rgba(0,0,0,0.65); }
  .modal-content { position: relative; background-color: white; margin: 3% auto; padding: 20px; width: 85%; height: 85%; border-radius: 8px; }
  .close { position: absolute; right: 18px; top: 8px; font-size: 32px; font-weight: bold; cursor: pointer; color: #333; }
  #pdfFrame { width: 100%; height: 95%; border: none; }
  main table:not(.design-table):not(.fea-table) { width: 100%; border-collapse: collapse; margin: 18px 0 24px; font-size: 15px; }
  main table:not(.design-table):not(.fea-table) th, main table:not(.design-table):not(.fea-table) td { border: 1px solid #c8ccd6; padding: 8px 12px; vertical-align: top; }
  main table:not(.design-table):not(.fea-table) thead th { background-color: #3f4a6b; color: white; font-weight: 600; }
  main table:not(.design-table):not(.fea-table) tbody tr:nth-child(even) { background-color: #f4f5f8; }
  .table-wrap { overflow-x: auto; }
</style>

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure43.png" | relative_url }}" alt="Normal stress contour of the final torque wrench design" width="700">
  <p>Final design: bending stress along a 0.25 in by 0.50 in Ti-6Al-4V handle under the rated 600 in-lbf.</p>
</div>

**Course:** MAE 3270, Mechanical Properties and Performance of Materials, Cornell University, Fall 2026<br>
**Partner:** Andrew Peene (each of us submitted our own design)

---

# The final design beats the baseline on every requirement

I designed a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The wrench reads torque from how far its handle bends. More bending means a more readable scale. The design had to deflect at least 1 in at rated torque without failing by yielding, crack growth or fatigue over $$10^5$$ fully reversed cycles.

The course provided a baseline design in M42 steel. It deflected only 0.421 in and failed the crack growth check. My design switches to aged Ti-6Al-4V titanium and reshapes the handle. It deflects 2.6 times as far, passes every safety factor and weighs one third as much.

| | Baseline (M42 steel) | Final design (Ti-6Al-4V, aged) | Requirement |
|---|---|---|---|
| Handle, L × h × b (in) | 16 × 0.45 × 0.50 | **15.5 × 0.50 × 0.25** | |
| Load-point deflection, hand calc | 0.421 in ❌ | **1.105 in** | ≥ 1.0 in |
| Load-point deflection, FEM | 0.467 in | **1.203 in** | ≥ 1.0 in |
| Safety factor (SF), yield | 10.4 | **2.57** | ≥ 2.0 |
| SF, crack growth | 1.06 ❌ | **3.26** | ≥ 2.0 |
| SF, fatigue | 4.22 | **1.54** | ≥ 1.5 |
| Weight | 1.04 lb | **0.34 lb** | |
| Material cost | $6.26 | **$3.96** | |

L is the lever arm from the drive center to the load point. h is the handle width in the load direction. b is the handle thickness. FEM stands for finite element method, the computer stress analysis I ran in Ansys Mechanical.

---

# Baseline Design

## Results

The handout's hand calculation models the handle as a cantilever beam clamped at the drive. A cantilever is a beam fixed at one end and loaded at the other. The user's force $$P$$ acts at distance $$L$$ from the drive, so $$P = M/L$$, where $$M = 600$$ in-lbf.

$$
\sigma_{max} = \frac{6M}{bh^2} \qquad \delta = \frac{PL^3}{3EI} = \frac{4ML^2}{Ebh^3}
$$

| Quantity | Hand calculation | FEM | Difference |
|---|---|---|---|
| Normal stress along the handle | 35.56 ksi | 33.67 ksi | −5.3% |
| Maximum normal stress anywhere | 35.56 ksi | 96.16 ksi | 2.7× |
| Load-point deflection | 0.421 in | 0.467 in | +11% |

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/baseline_NormalStressAlongLineZ.png" | relative_url }}" alt="Baseline normal stress along a line on the handle" width="650">
  <p>Baseline bending stress along the handle. It rises linearly from zero at the load point to 33.7 ksi near the drive.</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/baseline_normalStressZ.gif" | relative_url }}" alt="Baseline normal stress contour" width="650">
  <p>Baseline normal stress. The 96.2 ksi peak sits at the sharp corner where the drive meets the handle.</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/baseline_TotalDeformation.gif" | relative_url }}" alt="Baseline total deformation" width="650">
  <p>Baseline deformation. The load point moves 0.467 in, short of the 1 in requirement.</p>
</div>

## Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare?**

Along the handle they agree within 5.3%. The FEM stress rises linearly from zero at the load point toward the drive. Beam theory predicts exactly that linear moment distribution. The small gap has two sources. My measurement line ends short of the drive center, where the moment arm is shorter. Load transfer near the drive also redistributes stress locally. Beam theory only holds a few section depths away from where a load enters. This is Saint-Venant's principle.

The overall FEM maximum is 96.2 ksi, 2.7 times the hand value. It sits at the sharp inside corner where the drive meets the handle. That is a stress concentration, a local spike caused by abrupt geometry. Beam theory cannot capture it. With a perfectly sharp corner, the peak is a singularity. It keeps rising as the mesh gets finer, so its exact value depends on the mesh.

**2. How do the FEM and hand-calculated displacements compare?**

FEM gives 0.467 in. The hand calculation gives 0.421 in, about 11% less. The hand calculation assumes the handle is perfectly clamped at the drive. In the FEM model, only the upper 0.4 in of the drive is fixed. The 0.1 in below the clamp twists under the full torque, and the junction between drive and handle flexes. Both let the handle root rotate, and that rotation adds deflection at the load point. Shear deformation is negligible at this length-to-width ratio of about 35.

A quick estimate shows the drive twist explains most of the gap. I treated the unclamped drive as a 0.375 in square shaft, 0.1 in long:

$$
J \approx 0.1406\,a^4 = 0.1406\,(0.375)^4 = 2.78\times10^{-3}\ \text{in}^4
$$

$$
G = \frac{E}{2(1+\nu)} = \frac{32\times10^6}{2(1.29)} = 12.4\times10^6\ \text{psi}
$$

$$
\theta = \frac{T\ell}{GJ} = \frac{600(0.1)}{(12.4\times10^6)(2.78\times10^{-3})} = 1.74\times10^{-3}\ \text{rad}
$$

$$
\delta_{twist} = \theta L = (1.74\times10^{-3})(16) \approx 0.028\ \text{in}
$$

That covers about 60% of the 0.046 in gap. Local flexing at the junction likely accounts for most of the rest.

---

# My Design

## Design approach

**The design problem reduces to one material property ratio.** Three failure modes cap the stress the handle can carry:

$$
\sigma_{allow} = \min\left(\frac{S_y}{X_o},\ \frac{K_{IC}}{X_K\,F\sqrt{\pi a}},\ \frac{S_f}{X_S}\right)
$$

Here $$S_y$$ is yield strength, $$K_{IC}$$ is fracture toughness, $$S_f$$ is fatigue strength, $$F = 1.12$$ is the edge-crack geometry factor and $$a = 0.04$$ in is the assumed crack depth. The required safety factors are $$X_o = 2$$, $$X_K = 2$$ and $$X_S = 1.5$$. The crack check uses the stress intensity factor, which measures how strongly stress concentrates at a crack tip:

$$
K = F\,\sigma\sqrt{\pi a}
$$

Eliminating the thickness $$b$$ from the stress and deflection equations gives:

$$
\delta = \frac{2\,\sigma_{allow}\,L^2}{3\,E\,h}
$$

So deflection scales with $$\sigma_{allow}/E$$. The best material carries high stress before yielding, cracking or fatiguing, and bends easily. A long lever arm and a narrow width help too.

The baseline fails for exactly this reason. M42 steel is strong, but its fracture toughness is only 15 ksi√in. The crack check limits its stress to 18.9 ksi, and its high stiffness means that stress produces little deflection.

## Material selection

I pulled data for ten candidate materials from Ansys Granta. For a conservative design, I used the low end of each range for yield strength, fracture toughness and fatigue strength, and the midpoint for stiffness, density and price. Granta lists fatigue strength at $$10^7$$ cycles. The requirement is $$10^5$$ cycles, so these values understate the real strength.

I wrote a MATLAB script that sweeps L from 14 to 18 in, h from 0.25 to 0.75 in and b from 0.25 to 1.5 in for every material. It keeps only designs that pass all four requirements with a 1.10 in deflection target, then picks the lightest one.

| Material | $$\sigma_{allow}$$ (ksi) | Limited by | $$\sigma_{allow}/E$$ (×10⁻³) | Outcome |
|---|---|---|---|---|
| Ti-15V-3Cr-3Sn-3Al, STA | 57.7 | Fatigue | 3.70 | Works. Costs more and machines at half the speed |
| **Ti-6Al-4V, aged** | **59.3** | **Fatigue** | **3.55** | **Selected** |
| C17200 beryllium copper, TF00 | 59.6 | Crack | 3.13 | Works. Not recyclable, and hazardous to machine |
| Ti-6Al-4V, annealed | 31.6 | Fatigue | 1.90 | Works at 0.90 lb and $10.44 |
| 4340 steel, tempered at 425°C | 50.2 | Fatigue | 1.66 | Works at 1.16 lb. Fresh-water corrosion only "acceptable" |
| 17-7PH stainless, TH1050 | 44.3 | Crack | 1.49 | Works at 1.40 lb |
| 7075-T6 aluminum | 14.7 | Fatigue | 1.40 | No valid design |
| 17-4PH stainless, H1025 | 35.2 | Fatigue | 1.20 | No valid design |
| 6150 chrome-vanadium steel, tempered at 425°C | 35.5 | Crack | 1.19 | No valid design |
| 6061-T6 aluminum | 10.8 | Fatigue | 1.09 | No valid design |
| M42 steel (baseline) | 18.9 | Crack | 0.59 | No valid design |

STA means solution treated and aged, a heat treatment that strengthens the alloy.

**Aged Ti-6Al-4V gives the best overall design.** It ranks second on $$\sigma_{allow}/E$$, behind Ti-15-3 by only 4%. It costs less than Ti-15-3, machines twice as fast and is far easier to source. Granta rates it excellent in fresh and salt water and marks it recyclable. Its machining speed of 39 surface feet per minute is similar to 4340 steel's 34. The design weighs so little that its material cost comes in below the baseline's, even at $11.60/lb.

### Material properties used

| Property | Ti-6Al-4V, aged (Granta) |
|---|---|
| Young's modulus, $$E$$ | 16.7 × 10⁶ psi |
| Poisson's ratio, $$\nu$$ | 0.36 |
| Yield strength, $$S_y$$ | 148 ksi |
| Tensile strength | 160 ksi |
| Fracture toughness, $$K_{IC}$$ | 74.6 ksi√in |
| Fatigue strength at $$10^7$$ cycles, $$R = -1$$ | 88.9 ksi |
| Density | 0.160 lb/in³ |
| Price | $10.80 to $12.40/lb |

Here $$R = -1$$ means fully reversed loading, where the stress swings between equal tension and compression.

## Hand calculation results

The sweep selected L = 15.5 in, h = 0.50 in and b = 0.25 in. These are standard ¼ in × ½ in bar dimensions.

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/DimensionPlot.png" | relative_url }}" alt="Design space plot of deflection versus width and thickness" width="700">
  <p>Design space for Ti-6Al-4V aged at L = 15.5 in. Contours show load-point deflection. The star marks the chosen design. The region that meets every requirement is a narrow band around the star: a thicker bar fails the deflection target, and a thinner bar fails fatigue.</p>
</div>

```
=== Chosen design: Ti-6Al-4V aged ===
L = 15.50 in, h = 0.50 in, b = 0.25 in
load point deflection = 1.105 in (need 1.00)
max normal stress     = 57.60 ksi
SF strength           = 2.57 (need 2.0)
SF crack growth       = 3.26 (need 2.0)
SF fatigue            = 1.54 (need 1.5)
weight                = 0.31 lb
material cost         = $3.60
```

The safety factors follow directly from the root stress:

$$
X_o = \frac{148}{57.6} = 2.57 \qquad X_K = \frac{74.6}{1.12(57.6)\sqrt{\pi(0.04)}} = 3.26 \qquad X_S = \frac{88.9}{57.6} = 1.54
$$

## CAD model

I built the design in Autodesk Fusion. The bar is 16.5 in long overall, with the drive center 15.5 in from the load point.

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/cad_ss.png" | relative_url }}" alt="Isometric view of the torque wrench CAD model" width="700">
  <p>Isometric view of the Fusion model: a 0.25 in by 0.50 in Ti-6Al-4V bar with the 3/8 in square drive near one end.</p>
</div>

The dimensioned drawing shows every key dimension, including the drive size, corner radius and height.

<div class="milestone-links">
  <button onclick="openPDF('{{ site.baseurl }}/assets/pdfs/WrenchDrawing.pdf')">View Dimensioned Drawing</button>
</div>

<div id="pdfModal" class="modal">
  <div class="modal-content">
    <span class="close" onclick="closePDF()">&times;</span>
    <iframe id="pdfFrame" src=""></iframe>
  </div>
</div>

## FEM setup: loads and boundary conditions

The upper 0.4 in of the drive is fixed in all three directions. That represents the drive seated in a socket. A lateral force acts at the end of the handle:

$$
F = \frac{T}{L} = \frac{600}{15.5} = 38.7\ \text{lbf}
$$

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure29.png" | relative_url }}" alt="Loads and boundary conditions" width="650">
  <p>Loads and boundary conditions: fixed support on the upper 0.4 in of the drive (A) and the 38.7 lbf force at the load point (B).</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure15.png" | relative_url }}" alt="Mesh at the drive junction" width="650">
  <p>Mesh at the drive junction: hex elements in the drive and quadratic tetrahedral elements in the handle.</p>
</div>

## FEM results

**The FEM confirms the hand calculation wherever beam theory applies.**

| Quantity | Hand calculation | FEM | Difference |
|---|---|---|---|
| Load-point deflection | 1.105 in | 1.203 in | +8.9% |
| Bending stress, 0.5 in from drive center | 55.7 ksi | 55.2 ksi | −1% |
| Peak normal stress at the drive corner | n/a | 84.4 ksi / −87.1 ksi | 1.47 × root stress |
| Sensitivity | 0.00184 in per in-lbf | 0.00201 in per in-lbf | |

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure43.png" | relative_url }}" alt="Normal stress contour along the full handle" width="700">
  <p>Bending stress along the handle. One side is in tension and the other in compression, with zero stress along the centerline.</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure44.png" | relative_url }}" alt="Normal stress at the drive corner with probe" width="700">
  <p>Drive junction close-up. The probe on the tension face reads 55.2 ksi. The peak of 84.4 ksi sits at the sharp corner.</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure62.png" | relative_url }}" alt="X directional deformation probed at the load point" width="700">
  <p>Load-point deflection of 1.203 in, probed in the load direction.</p>
</div>

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure40.png" | relative_url }}" alt="Total deformation of the final design" width="700">
  <p>Total deformation. It matches the directional result within 0.03%, so nearly all motion is in the load direction.</p>
</div>

**Deflection.** The FEM deflection runs 8.9% above the hand value. The baseline showed the same pattern, for the same reason: the drive twists and the junction flexes. The gap is a little larger here because titanium's shear modulus is half of steel's. Repeating the drive twist estimate with $$G \approx 6.2\times10^6$$ psi:

$$
\theta = \frac{600(0.1)}{(6.2\times10^6)(2.78\times10^{-3})} = 3.5\times10^{-3}\ \text{rad} \qquad \delta_{twist} = \theta L = (3.5\times10^{-3})(15.5) \approx 0.054\ \text{in}
$$

That covers about 55% of the 0.098 in gap.

**Sensitivity.** The sensitivity is the indicator travel per unit torque:

$$
S = \frac{\delta}{T} = \frac{1.203\ \text{in}}{600\ \text{in-lbf}} = 2.0\times10^{-3}\ \text{in per in-lbf}
$$

That is about 0.2 in of travel per 100 in-lbf, 2.6 times the baseline's sensitivity.

**Safety factors from the FEM stress.** At the 55.2 ksi probe:

$$
X_o = \frac{148}{55.2} = 2.68 \qquad X_K = \frac{74.6}{1.12(55.2)\sqrt{\pi(0.04)}} = 3.40 \qquad X_S = \frac{88.9}{55.2} = 1.61
$$

All three pass.

**The drive corner is the design's weak point.** The peak of 84.4 ksi at the sharp corner between the drive and the handle is 1.47 times the root bending stress. At that peak, the yield SF drops to 1.75 and the fatigue SF to 1.05. Ansys's Stress Tool reports a minimum SF of 0.75 at the same junction. Along the handle it shows roughly 2.5, which matches the hand result. These corner values come from a geometric stress concentration at a re-entrant corner. With a perfectly sharp corner and an element size near 0.1 in, they are mesh-dependent and not converged. A production wrench would add a fillet at this junction and verify the local fatigue margin with a refined, converged mesh.

<div class="fig">
  <img src="{{ "/assets/images/MEPortfolio/3270/StaticFigure46.png" | relative_url }}" alt="Stress Tool safety factor" width="700">
  <p>Ansys Stress Tool safety factor. The minimum sits at the drive junction. The handle reads near 2.5.</p>
</div>

## Weight, cost and environmental summary

| Item | Value |
|---|---|
| Weight | 0.34 lb (CAD volume of 2.132 in³ × 0.160 lb/in³) |
| Material cost | $3.96 at $11.60/lb (range $3.68 to $4.23) |
| Recyclability | Recyclable. 49% recycled content in current supply |
| Corrosion resistance | Excellent in fresh and salt water. Susceptible to stress corrosion cracking in chlorides |
| Machinability | Machining speed of 39 sfm, similar to 4340 steel. Prone to galling, which anodizing prevents |

The hand calculation's 0.31 lb counts only the 15.5 in handle. The CAD weight includes the drive and the bar beyond it.

---

# Reflection

**1. What other environmental, economic, safety or aesthetic factors would we consider for a product we planned to sell?**

Several factors outside this project's scope would matter for a real product. The first is drive wear. Titanium galls, meaning its surfaces tear and stick when they slide under pressure, so a titanium drive would wear quickly in steel sockets. A hardened steel drive insert or an anodized coating would solve that. Embodied carbon matters too. Titanium production emits about 27 lb of CO₂ per lb of metal, while 4340 steel emits under 2. A light design narrows that gap, but a steel wrench still has a smaller footprint.

Safety and usability raise their own questions. An overloaded wrench should bend visibly before it breaks, so it never fails suddenly in the user's hand. Commercial torque tools must also stay within published accuracy limits, typically a few percent, over their service life. The handle needs room past the load point for a grip, and the indicator scale has to be readable at arm's length. Hand sweat contains chlorides, and titanium is susceptible to stress corrosion cracking in chlorides. Finally, anodizing gives titanium durable color options that help a product stand out.

**2. What additional knowledge and skills would we need to fully design, cost and manufacture this wrench?**

The design itself needs better data and analysis. We would need real fatigue data at $$10^5$$ cycles, plus notch sensitivity, to size a fillet at the drive with confidence. We would also need converged FEM practice, including mesh refinement studies and modeling of fillets and contact between parts.

Building and selling the wrench requires a different set of skills. Titanium manufacturing involves its own machining parameters, solution treating and aging, and anodizing. A real cost estimate must cover machining time, tooling wear, finishing and production quantity, not just raw material. The drive fit calls for geometric dimensioning and tolerancing (GD&T). The product must also meet the American Society of Mechanical Engineers (ASME) and International Organization for Standardization (ISO) standards for square drives and hand torque tools. Proving all of this takes testing: strain gauge measurements, calibration against a reference standard and physical fatigue tests.

**3. Beyond Google and AI, how would we acquire this knowledge if our jobs depended on it?**

We would start with experienced people. Machinists, manufacturing engineers and supplier application engineers know practical limits that datasheets leave out. Professors and industry mentors can point to the right references quickly.

Next we would go to primary references. The published torque tool standards define accuracy and drive dimensions. The Metallic Materials Properties Development and Standardization (MMPDS) handbook gives certified design values for aerospace alloys. Textbooks such as Shigley's and the Machinery's Handbook cover design methods and shop practice.

Finally, we would learn by doing. Tearing down competing wrenches shows how manufacturers solve the same problems. Machining prototypes and testing them to failure settles anything the references leave open.

**4. Why is lifelong learning essential for engineers, and how do we envision approaching it?**

Engineering tools, materials and standards keep changing, and every new project raises questions coursework never covered. Software results also need an engineer who knows what the answer should look like. An FEM model with a wrong material or boundary condition still produces a confident-looking result. Only a hand estimate catches the mistake.

We plan to keep learning in three ways. We will take on projects slightly beyond what we already know. We will learn from experienced engineers and technicians. And we will check every tool's output against a hand calculation. When moving into a new field, we will study its standards and its documented failures first.

<script>
function openPDF(pdfPath) {
  document.getElementById("pdfFrame").src = pdfPath;
  document.getElementById("pdfModal").style.display = "block";
}
function closePDF() {
  document.getElementById("pdfFrame").src = "";
  document.getElementById("pdfModal").style.display = "none";
}
window.onclick = function(event) {
  const modal = document.getElementById("pdfModal");
  if (event.target === modal) closePDF();
}
</script>
