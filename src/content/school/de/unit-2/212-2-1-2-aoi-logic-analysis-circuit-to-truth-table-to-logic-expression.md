---
title: '2.1.2 AOI Logic Analysis'
courseSlug: de
unit: unit-2
order: 212
decks:
  - pdf: '/decks/de/unit-2/212-2-1-2-aoi-logic-analysis.pdf'
    title: '2.1.2 AOI Logic Analysis — answers'
---

Also an answers activity — analysis rather than a build. Here the circuit is the starting point: read an AND-OR-Invert schematic, work out its truth table, pull the minterms and write the sum-of-products expression, then derive the expression a second way straight from the gates and show the two agree.

The two-input circuit F1 comes out to X̅Y + XY̅ — exactly exclusive-OR. The three-input F2 starts as four minterms and combines down to RST + R̅ST̅ + RS̅. Doing it both ways, from the truth table and from the circuit, lands on identical tables and equivalent expressions every time; the expressions just look different until you combine terms. My teacher okayed skipping the TP steps and going straight to the answers.
