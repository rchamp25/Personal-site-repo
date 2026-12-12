---
# Written 2026-10-03 from Ross's write-up in the NailsByGabs repo
# (docs/PROJECT_ARCHITECTURE.md); brought up to date 2026-11-16 from the same
# doc and the repo's commits through 2026-11-03 (overhaul, loyalty, cuticle
# oil, Turnstile, Thanksgiving theme). Left out at Ross's request: the
# no-payments reasoning, the revenue figure, and admin setup details. Also left
# out: the owner's email setup and the salon's town names. Built for a local
# nail artist; kind is personal (not paid client work).
title: "NailsByGabs"
summary: "A booking and portfolio site for a solo GelX nail artist."
kind: personal
problem: "A solo nail artist needed one place to show off her work and let clients book on a schedule she controls. A third-party booking embed was more than the business needed, so I built booking right into the site."
role: Full-Stack Developer
start: "2026-06"
stack: ["Next.js", "React", "TypeScript", "Tailwind CSS", "Supabase", "PostgreSQL", "Resend", "Google Calendar API", "Cloudflare Turnstile", "GitHub Actions", "Vercel"]
# Public since 2026-10-03.
repo: https://github.com/rchamp25/NailsByGabs
demo: https://nailsbygabs.org
featured: true
order: 1
# The current NailsByGabs logo (public/branding/NailsByGabsLogo.png in its
# repo, adopted 2026-10-27), unedited: pink on a solid white ground, so the
# frame is white to match.
image:
  kind: logo
  src: ../images/projects/nailsbygabs-logo.png
  alt: "Nails by Gabs logo: “NAILS” in large pink outlined letters, “By Gabs” in white script across them, and a pink bow"
  background: "#ffffff"
placeholder: false
---

NailsByGabs started as a marketing site with a third-party booking embed. It grew into a custom booking platform with a loyalty program, tools for the owner, and seasonal themes. It runs on Next.js, with Supabase handling accounts and data.

- **Booking:** clients sign in with a verified email and pick an open slot on a week or month calendar. The database runs every booking, so two clients can never grab the same slot, and members-only times stay held for loyalty members until 24 hours before.
- **Owner tools:** the owner manages slots and loyalty members, edits the services and gallery pages right on the site, and follows bookings on a dashboard. Every appointment change syncs to her Google Calendar, and clients get confirmations and reminders by email.
- **Locked down:** row-level security keeps each client to their own bookings, Cloudflare Turnstile guards sign-in, and GitHub Actions checks and builds every push.
- **Gallery and themes:** a gallery filtered by style, served from an image pipeline that shrank 238 MB of photos to 9.4 MB. The owner can swap between three color themes, plus Halloween and Thanksgiving themes that switch back on a schedule.
