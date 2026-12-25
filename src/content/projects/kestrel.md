---
title: 'Kestrel'
summary: "A from-scratch Minecraft 1.8.9 game client in Rust — its own renderer, networking and UI, no JVM — aimed at competitive players who want a fast, private client. In active development, not released."
date: 2026-12-16
updated: 2026-12-17
tech: ['Rust', 'wgpu', 'Networking', 'GPUI']
repo: 'https://github.com/connerglover/kestrel-client'
featured: false
draft: false
---

Competitive Minecraft players use custom clients — Lunar and the like — for a
faster, cleaner game than the default. Those clients are closed, and most want an
account and track what you do. Kestrel is an attempt at a free, open, private
alternative: a Minecraft Java Edition 1.8.9 client built from scratch in Rust,
with its own renderer and networking and no Java runtime at all.

> **In progress — no release yet.** This is the most unfinished thing on the
> site, and I'm including it because the engineering is real even though the
> product isn't. There is no public build and no "it plays Minecraft" claim.
>
> **How it's being built.** I run it with AI coding agents against a written
> specification I own; I make the architecture and scope decisions. The status
> below is deliberately conservative about what's actually been proven.

## What's there

The goal is a standalone client that speaks to ordinary 1.8.9 servers while
owning everything on the player's side — the window, the rendering, the input, and
the local state — with no inherited game engine underneath it. So far the pieces
that exist and are tested are the hard infrastructure:

- The **1.8 network protocol** — the encrypted handshake, packet compression, and
  decoding of terrain, entities and block states
- A **wgpu renderer** that turns that world data into frames, checked with actual
  pixel read-back rather than "it looked right"
- **Movement, collision and reconnection**, exercised against a large suite of
  synthetic sessions
- A **GPUI launcher** and a plan for deeply customisable HUDs and shaders

## What it is not, yet

Every result in the repository is from synthetic fixtures and offscreen rendering
— invented packets, keys and inputs, not a real server. It has **not** been shown
joining a live game, and I don't claim it has. The project tracks that gap in an
acceptance ledger that separates "proven in a test" from "proven against a real
server," and most of the gameplay-facing rows are deliberately still open. I'd
rather show an honest work-in-progress than a screenshot that implies more than is
true.
