---
# Written from the build itself (2026-10-02); Ross may add his own commentary.
# The repo is private, so no repo link, and no
# live-site link: visitors are already on it.
title: "Personal Site"
summary: "This site: a dark lab-notebook portfolio built with Astro."
kind: personal
problem: "I wanted one home for my school and personal projects, experience, and contact details that stays fast, reads well on any screen, and is easy to update as new work comes in."
role: Full-Stack Developer
start: "2026-09"
stack: ["Astro", "TypeScript", "Tailwind CSS", "View Transitions", "Canvas 2D", "Vercel"]
# Not on Home's Highlights (Ross, 2026-10-03); still on /projects.
featured: false
order: 5
# No image (Ross, 2026-12-12): no plate renders. Add an image block with src and alt to show one.
placeholder: false
---

I built this site with Astro and strict TypeScript, and it's hosted on Vercel at its own domain. Everything it says lives in Markdown and YAML files checked against a schema, so a half-filled entry breaks the build instead of going live.

- **Lab notebook look:** a warm-black palette with one oxide accent, set as Tailwind CSS v4 tokens, and three self-hosted typefaces.
- **Motion:** page transitions where the header and footer hold still while the content rises out and in, and a project's title that carries over from its row into its own page.
- **Graphite dust:** the field of fine specks behind this text, hand-written on a canvas. Your cursor or finger brushes it aside, scrolling stirs it, and it switches itself off on devices that can't keep up.
- **Accessibility:** WCAG 2.2 AA contrast, visible keyboard focus, and full support for reduced motion, checked with axe on every page.
