---
# Written 2026-10-04 from Ross's write-up (yumyum.io/WRITEUP.md in its repo,
# as of 2026-10-04). Left out, as with Personal Site and IdleShapes: the AI
# Studio starting point; nothing claims it was built from scratch. Also left
# out: the old dev password and other security details beyond what the site
# needs.
title: "yumyum.io"
summary: "A browser action RPG: three classes, an 18,000-unit world, crafting, and a boss in every corner."
kind: personal
# Ross's own words (2026-10-04), lightly edited.
problem: "I wanted to build a prototype based on one of my favorite games. I scaled it up with a multiplayer server, then went back to single-player because of the cost, so now it plays straight from a link with no account needed and no paid server."
role: Full-Stack Developer
start: "2025-11"
stack: ["TypeScript", "React", "Canvas 2D", "Vite", "Tailwind CSS", "Supabase", "PostgreSQL", "Vercel", "Playwright"]
repo: https://github.com/rchamp25/yumyum.io
demo: https://yumyum-io.vercel.app
featured: false
order: 4
# No image (Ross, 2026-12-12): no plate renders. Add an image block with src and alt to show one.
placeholder: false
---

yumyum.io is a single-player action RPG that runs right in your browser. You pick one of three classes and fight your way out from a safe village across an 18,000 × 18,000 world with up to 1,750 enemies, crafting gear on the way to the bosses in the four corners. I started it in November 2025 and gave it a full overhaul for its public release in October 2026.

- **Same speed on every screen:** movement used to advance once per frame, so on a 144 Hz monitor the whole game ran 2.4 times faster. A fixed-timestep loop fixed that.
- **Lost features, found:** going single-player had quietly dropped six features, including the safe zone, bosses, and fast travel. They're back, along with about 25 bug fixes, all checked by 75 Playwright tests.
- **Sign in or just play:** Google sign-in through Supabase, or play as a guest with your save kept in the browser.
- **No server to pay for:** the old multiplayer server is gone. The game is a static Vercel deploy with one small daily job that keeps the free Supabase project awake.
