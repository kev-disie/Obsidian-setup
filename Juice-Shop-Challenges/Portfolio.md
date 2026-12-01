PROJECT BRIEF: security portfolio website (new project, fresh repo)

GOAL
A security-focused personal portfolio + writeup site. Custom project name and
custom domain/TLD (not yet chosen). Own GitHub repo. Standard project structure.

LOOK & FEEL
Sleek, dark, "silent but loud": quiet and minimal on the surface, a bit taunting
underneath. Aesthetic and technical at once. Terminal/status-line touches,
monospace headings, one accent color, background images, almost no animation.
References (structure only, I'll send screenshots for visuals):
- v1c70rn00b.github.io: profile-first hero, background image, avatar, social
  links, mentorship/resources pages, ticker-style footer
- 7r00t.github.io: Hugo + Blowfish; Posts, Stats, Cheatsheets, Tools, Contact;
  cards with thumbnail, date, word count, read time, tags/categories;
  reader controls (font size, zen mode)
Homepage must lead with identity + latest work, not a file browser.

STACK
Frontend: TypeScript + HTML + CSS
Backend: Python + FastAPI
Database: MongoDB
Cache: Redis
I write the code myself; I want guidance, review and debugging, not a dump.

CONTENT SOURCE & MIGRATION (later, when the site is production-ready)
- ~4 folders of writeups (Juice-Shop-Challenges, PicoCtf, PwnZone-CTF-2026,
  Server-Side-Vulnerabilities/{Access-control,Authentication}), each one .md
  file with images embedded as base64 in the same file (Obsidian + Image Baker).
  Source stays one .md per writeup; extracted images are generated output only.
- Existing publish dates must NOT change. Plan: one-time script writes each
  file's first-commit date into front matter before anything moves.
- Display format DD/MM/YY (19/10/26); store ISO.
- Cleanup needed first: duplicate H1 vs filename, filenames with spaces -> slugs,
  remove a cracked-Burp note, move misfiled setup note.
- Current site (kev-disie.github.io/Obsidian-setup) stays live until cutover.
  Do not transfer that repo; create the new one fresh.

FEATURES WANTED
Cards (image, title, excerpt, date, read time), folder/category browsing, tags,
double-tap image zoom, and a riddle gate (sudo / whoami / SSH port 22) that is
enforced server-side, not just cosmetic.

SECURITY REQUIREMENTS
Locked-down CORS, input validation, secrets in env vars, Mongo auth, HTTPS only,
rate limiting via Redis. Frontend should degrade to a static JSON snapshot if
the API is down.

OPEN DECISIONS
Project name, domain/TLD, hosting (VPS vs managed), color/accent, final nav.

STYLE OF HELP
Straightforward answers, no fluff, tell me when something is a bad idea.