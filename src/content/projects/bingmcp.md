---
# Written 2026-11-16 from the HackBU-2026 repo (github.com/mitoiscool/HackBU-2026,
# public, a teammate's account; READMEs and code as of 2026-03-12) and Ross's
# account of his part: he found and reverse-engineered every campus API with
# Chrome DevTools, helped scaffold the backend architecture, and made the Baxter
# mascot images. A team project: the rest of the code is credited to the team,
# not Ross. No image at Ross's request. No placement or award is known.
title: "BingMCP"
summary: "An AI campus assistant that answers Binghamton students' questions with live campus data."
kind: hackathon
event: "HackBU 2026"
problem: "Everyday campus questions, like whether a washer is free, when the next bus comes, or what's for dinner, have answers spread across six university systems with no public APIs. An AI assistant couldn't reach any of them."
role: "Campus API Research and Backend"
start: "2026-03"
end: "2026-03"
stack: ["Python", "FastMCP", "Model Context Protocol", "httpx", "asyncio", "Next.js", "React", "TypeScript", "Tailwind CSS", "Vercel AI SDK", "Gemini"]
repo: https://github.com/mitoiscool/HackBU-2026
featured: true
order: 2
placeholder: false
---

We built BingMCP as a team at HackBU 2026, over one weekend in March. It's a Python server that hands live Binghamton data to an AI model as seven tools through the Model Context Protocol, plus a chat app where an assistant named Baxter uses them. My part was the data: I found and reverse-engineered every campus API it reads by tracing network traffic in Chrome DevTools, helped scaffold the backend, and made the Baxter mascot images.

- **Six undocumented sources:** live buses, washer and dryer counts for 31 laundry rooms, dining menus, gym occupancy, open study rooms, and campus events, all read from the private endpoints the university's own sites use.
- **Messy data, clean answers:** dining hours come buried in a nested page layout and library rooms need a page scrape plus a form request. Each tool turns its source into tidy JSON the AI can use.
- **Keeps going when a source doesn't:** caches keep answers quick, and a campus site that's down just returns "unavailable" instead of breaking the chat.
- **Baxter:** a Gemini chat that calls the tools, shows each result as a live card, and tailors answers to your laundry room, dining hall, and dietary needs.
