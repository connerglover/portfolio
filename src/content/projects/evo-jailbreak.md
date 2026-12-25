---
title: 'TI-84 Evo Native Code'
summary: "Getting a locked-down calculator to run native ARM code from an ordinary Python program — a memory-safety exploit in the device's Python runtime, a native app launcher built on top of it, and the whole chain verified on real hardware."
date: 2026-11-25
updated: 2026-12-17
tech: ['C', 'ARM assembly', 'Python', 'Exploitation', 'Reverse engineering']
repo: 'https://github.com/connerglover/evo-jailbreak'
cover:
  src: '/images/projects/evo-jailbreak/evo-shell.png'
  alt: "A native app launcher running on the calculator screen, titled EVO SHELL, listing three native apps and showing RETURNS 42"
  width: 1280
  height: 800
featured: true
draft: false
---

The TI-84 Evo runs Python, but only Python — there's no supported way to run your
own native code on it, and the parts that could are walled off. This project
finds a way through: it gets the calculator to execute precompiled ARM code
starting from nothing more than a normal Python program you send over the usual
cable. No modified operating system, no debugger attached to the device.

> **How it was built.** I ran this with AI coding agents, and the FlowEVO port
> below was written by an agent under my supervision. I set the target, made the
> calls about what counted as proof, and — most importantly here — it's my own
> calculator, and the hardware results are from running this on it. This is
> security research on a device I own, not an attack on anyone else's.

## The idea

The exploit is a memory-safety bug in the calculator's own Python runtime. You
make a small `bytearray`, take a `memoryview` of it, then grow the array — and on
this build the view keeps pointing at the old, freed memory. After the garbage
collector hands that same memory to a new function object, the stale view can
write straight into the internals of a live function: change where it says its
code is, point that at a tiny hand-written trampoline, and the next ordinary
Python call jumps into precompiled ARM instructions instead. The payload is
compiled on a computer ahead of time; Python never compiles anything, it just
holds the bytes while the corrupted call runs them.

The smallest version returns the number 42 to prove native code ran. It's an
approach inspired by the "Artifice" technique, adapted to this calculator's
runtime and its exact object layout.

## From a trick to something usable

A one-off proof isn't much use, so the repository builds it up into tools:

- A **build pipeline** that compiles your own freestanding C or ARM assembly into
  a relocation-free payload and packages it as a sendable Python file
- A **graphical app launcher** (`EVOSHELL`) that bundles several native apps,
  draws a menu, and runs the one you pick
- A **native menu wired into the calculator's home screen**, and a modular loader
  that keeps app packages in archive and reinstalls itself after a reboot
- **FlowEVO**, an in-progress port of Tommy Bell's FlowCE (itself based on
  Bernard Parisse's KhiCAS) to the Evo, which runs real upstream calculator code
  in the emulator

## Showing the work, and its limits

Native code execution is easy to claim and hard to prove, so every result here is
backed by evidence and labelled by how strong it is. The emulator runs — from my
[TI-84 Evo emulator](/projects/ti84evo-emu/) — save instruction traces and
screenshots showing the processor actually reaching the payload's instructions.
On top of that, several pieces have been run on a physical calculator: the
minimal `NATIVE 42` payload, the home-screen native menu, and a couple of the
SmartPad hooks all reported working on real hardware.

The write-ups are careful about what *hasn't* been shown — emulator results
aren't hardware results, a user report isn't a captured trace, and the whole
thing runs in the calculator's ordinary Python context. It doesn't break into the
secure part of the chip or install anything permanent. That honesty is the point:
it's the difference between a demo and a claim you can trust.
