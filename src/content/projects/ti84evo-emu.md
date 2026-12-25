---
title: 'TI-84 Evo Emulator'
summary: "A low-level emulator for TI's newest graphing calculator, written in Rust — a full ARMv8-M CPU, the peripherals, and enough reverse-engineered hardware to boot the real OS, with a debugger, USB tools and a GDB stub on top."
date: 2026-10-13
updated: 2026-12-18
tech: ['Rust', 'ARMv8-M', 'egui', 'Reverse engineering', 'GitHub Actions']
repo: 'https://github.com/connerglover/ti84evo-emu'
cover:
  src: '/images/projects/ti84evo-emu/emulator.png'
  alt: 'The emulator desktop app: a rendered TI-84 Evo on the left, with registers and a live disassembly panel on the right'
  width: 1060
  height: 960
featured: true
draft: false
---

The TI-84 Evo is Texas Instruments' newest graphing calculator, and unlike the
calculators before it there was no emulator for it and almost no public
documentation of how it works inside. This is one — a Rust program that pretends
to be the calculator's hardware well enough that the calculator's own operating
system boots on it and runs.

> **How it was built.** I ran this project with AI coding agents. I set the
> goals, made the design and reverse-engineering calls, and checked the work; the
> agents wrote most of the Rust to that spec. The parts I trust most below are
> the ones pinned to a real device — the boot trace and the hardware notes — and
> those are mine to stand behind.

## What it has to pretend to be

A calculator is a small computer, and emulating one means writing a stand-in for
every piece the software expects to find:

- **The processor.** `crates/armv8m` is an interpreter for the ARMv8-M Mainline
  instruction set — the Thumb-2 and DSP instructions, exceptions and interrupts,
  and TrustZone's secure/non-secure split, which this chip actually uses.
- **The peripherals.** `crates/evo-hw` models the memory map and the hardware
  behind it: flash, the LCD, the keypad, timers, the UARTs, the SPI bus to the
  screen, a crypto block and a hardware random-number generator.
- **The machine around them.** `crates/evo-core` is the scheduler, save states,
  first-boot provisioning, and a GDB stub you can attach a real debugger to.

It ships with **no TI code, OS images or artwork** — you supply your own OS
bundle from your own calculator, and the emulator is just the machine it runs on.

## Reverse-engineering the boot

The hard part wasn't the CPU, it was that nobody had written down what the
hardware does, so the OS just reset in a loop and gave no clue why. Getting past
that meant reading the secure firmware by hand and building throwaway fakes for
one peripheral at a time until the next thing printed.

The root cause of the reset loop turned out to be the flash memory-protection
driver: it reads two configuration registers that were unmapped and read back as
zero, so the OS thought it controlled a single 32-byte block, tried to configure
a megabyte, failed, and called a panic that resets the chip. Modelling those
registers got the secure image to hand off to the non-secure part of the OS,
which prints `Starting BSP 7.1.0.4413` and draws the TI logo into a 240×320
framebuffer. Along the way the CPU itself had a bug — one store instruction was
being rejected as invalid when both of its registers were the same, which the
firmware's `memset` relies on. All of this is written up in `docs/hardware/`,
because it didn't exist anywhere else.

## Fast enough to be real

The calculator's processor runs at 156 MHz, so to feel like the real thing the
emulator has to execute about 156 million instructions per second of wall-clock
time. The first working version managed roughly 13–27 million. A series of
optimisation passes — a page table for memory lookups, a decoded-instruction
cache, skipping work when nothing is pending, stepping in batches — got it to
**160–164 million cycles per second**, i.e. a little faster than the hardware it
imitates.

## What you can do with it

The desktop app (built with egui) shows the calculator and a set of debug
panels: a disassembler, memory and register views, breakpoints and watchpoints,
a bus monitor. A USB panel does the things TI's own software does — send files
and Python programs, pull screenshots, update the OS — but against the emulated
calculator, with no cable. There's also a headless command-line runner for
scripted reverse-engineering, which is what most of the boot investigation ran
on.

It's MIT-licensed, built for Windows, macOS and Linux by CI, and the CPU and UI
are covered by a test suite and image snapshots. TI-84 Evo is a trademark of
Texas Instruments; this project isn't affiliated with or endorsed by them.
