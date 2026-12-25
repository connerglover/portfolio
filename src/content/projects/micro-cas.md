---
title: 'MicroCAS'
summary: "A full computer algebra system that runs on a TI-84 Evo — exact algebra, calculus, differential equations and step-by-step working, written in the calculator's own Python with a textbook-style editor, and installed from the browser over USB."
date: 2026-10-10
updated: 2026-12-18
tech: ['Python', 'MicroPython', 'Computer algebra', 'Cloudflare', 'GitHub Actions']
repo: 'https://github.com/connerglover/micro-cas'
demo: 'https://cas.connerglover.com'
cover:
  src: '/images/projects/micro-cas/microcas.png'
  alt: 'MicroCAS on the calculator screen, showing an exact sum of fractions, an indefinite integral evaluating to arctan(x)+C, and a definite integral'
  width: 1280
  height: 800
featured: true
draft: false
---

The TI-84 Evo ships with a cut-down Python but no computer algebra system — it
won't give you an exact answer, factor a polynomial, or show the steps of an
integral. MicroCAS adds one, written entirely in the calculator's own Python, so
it installs as regular files and needs no modified firmware.

> **How it was built.** I ran this with AI coding agents under my direction: I
> set the scope, made the design decisions, and tested every release on my own
> calculator, and the agents wrote most of the code to that spec. The hardware
> results below — including the failures — are from real runs on the device.

## What it does

It's a real CAS, not a formula lookup:

- **Exact arithmetic** with radicals and complex numbers — big powers like
  `3^(2^20)` stay exact
- **Algebra** — simplify, expand, factor, partial fractions, polynomial division,
  completing the square
- **Equations** — including systems and inequalities: `solve(x^2-5x+6>0,x)` gives
  `x<2 or x>3`
- **Calculus** — derivatives and mixed partials, limits, indefinite and definite
  integrals, Taylor series and sums
- **Differential equations** written the way they are in class:
  `desolve([dp/dt=k(600-p),p(0)=200,p(2)=500])` solves for both `p` and `k`
- **Step-by-step working** for derivatives, integrals, limits, equations and
  differential equations
- **Vectors** — dot and cross products, norm, gradient, divergence, curl
- A **MathPrint 2D editor** with fraction, root, integral, sum and limit
  templates, a scrollable history, and answer forms you can cycle through

Every result is checked on the desktop against SymPy before it ships.

## Fitting a CAS into a calculator

The hard constraint isn't the math, it's the machine. The device gives you a
Python 3.4 subset, about ten frames of call depth, and a heap measured in
kilobytes — a real CAS normally assumes none of those limits. So the engine is
built around them: expressions are a hash-consed graph of flat tuples with their
own interning table, searches run inside releasable memory regions, and a static
checker enforces the call-depth budget before anything reaches the calculator.

The first version taught me how unforgiving that is. It shipped as 236 separate
library files, and on the real calculator it took **5 minutes 30 seconds to
boot** and then crashed on a drawing call whose signature was different on the
device than on the desktop. The rebuild packs the same code into 37 bundles to
cut the import cost, and the project now keeps three kinds of evidence strictly
apart — desktop tests, runs on a native MicroPython build, and runs on the actual
hardware — because the only one that counts for "it works" is the last.

## Installing it

Getting dozens of files onto a calculator by hand is miserable, and sending them
all to the wrong place runs the device out of memory. So the installer at
[cas.connerglover.com](https://cas.connerglover.com) talks to the calculator
directly from the browser over a USB cable: it removes any old version and sends
each file where it belongs — the compiled libraries to archive, the launcher to
RAM — with a progress readout. It's a static site deployed to Cloudflare, and
tagging a release builds the package, tests it on native MicroPython, and
publishes both the download and the installer.
