---
# Written 2026-10-03 from Ross's write-up (IdleShapes-portfolio-context.md,
# facts as of 2026-10-03). Kept inside its guardrails: no player or download
# numbers, Windows only, unsigned installer (not mentioned), offline apart from
# update checks, and no "from scratch" claim. The starter template and AI
# assistance are not mentioned, matching Ross's choice on Personal Site.
title: "IdleShapes"
summary: "A physics idle game for Windows where bouncing shapes shatter procedurally generated glass."
kind: personal
problem: "An idle game lives on endless levels and on progress that keeps building while you're away. I wanted levels that never run out, a game that keeps playing in the background, and updates that reach players without running a server."
role: Solo Developer
start: "2026-02"
stack: ["TypeScript", "React", "Matter.js", "d3-delaunay", "Electron", "Vite", "Tailwind CSS", "Vitest", "GitHub Actions"]
repo: https://github.com/rchamp25/IdleShapes
download: https://github.com/rchamp25/IdleShapes/releases/latest
featured: true
order: 3
# No image (Ross, 2026-12-12): no plate renders. Add an image block with src and alt to show one.
placeholder: false
---

IdleShapes is a Windows idle game built on a real 2D physics engine. Shapes from triangles up to decagons ricochet around an arena and chip away at a field of glass shards, and every hit earns money for more shapes, more power, and auras. I prototyped and shipped it over two days in February 2026, then cleaned it up and open-sourced it as v1.2.7 in October.

- **Endless levels:** each level is a seeded Voronoi diagram, smoothed so the shards come out evenly sized, and a given level always looks the same.
- **Physics that never naps:** the physics runs on its own timer, apart from the screen's frame rate, so the game keeps playing at full speed even while minimized.
- **Updates itself, keeps your saves:** the installer pulls new versions from GitHub Releases in the background, and old saves are upgraded on load so no update wipes your progress.
- **Cleaned up for release:** I split a 1,000-line engine into 10 modules, turned on TypeScript strict mode, added 38 unit tests, and took `npm audit` from 32 findings to 0.
