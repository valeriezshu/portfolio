---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design and analysis of a 12 m aluminum Pratt truss pedestrian bridge
technologies:
  - Structural Analysis
  - Truss Design
  - Aluminum 6061-T6
featured: false   # change to true to always show this project on your home page
---

For ENGRD 2020 at Cornell, I designed a lightweight pedestrian bridge spanning a 12 m
gorge and carrying a uniformly distributed 30 kN load. The design is a six-panel Pratt
truss, 12 m long and 2 m tall, built from round hollow aluminum 6061-T6 tube. Every
member had to satisfy a factor of safety of 2, and the finished structure has a total
member mass of 62.6 kg (31.3 kg per truss).

I chose the Pratt layout because its long diagonals are in tension, where they can stay
light, and only the short verticals are in compression, where buckling drives tube size.
A Howe truss would put the long diagonals in compression and need heavier tubes, and a
Warren truss has diagonals in compression too and leaves the top chord unsupported
without verticals. I used the minimum allowed height of 2 m because taller trusses cut
the force in the horizontal chords but add more vertical and diagonal material than
they save. I chose aluminum over steel for its lower weight: steel is stiffer, but
stiffness was not the limiting factor.

The full write-up, with the member force table and deflection calculation, is below.

<object data="{{ '/assets/pdfs/truss-bridge-design.pdf' | relative_url }}" type="application/pdf" width="100%" style="height: 90vh; min-height: 600px; border: 1px solid #ddd; border-radius: 6px;">
  <p>Your browser can't display the PDF here.
  <a href="{{ '/assets/pdfs/truss-bridge-design.pdf' | relative_url }}">Open the PDF</a> instead.</p>
</object>

<p><a href="{{ '/assets/pdfs/truss-bridge-design.pdf' | relative_url }}" target="_blank" rel="noopener">Open the PDF in a new tab ↗</a></p>
