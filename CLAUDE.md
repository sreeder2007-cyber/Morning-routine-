# Notes for Claude: the family's Morning-routine repo

Read this first. It's the running memory of how this project works, what was decided, and what's
still open, so a new session doesn't have to rediscover it. **Keep it current:** update the
"Current state" and "Open items" sections whenever something changes, in the same commit.

**This repository is public.** Names (Scott, Carolyn, Paul, Ellie) are fine here; Scott said so.
Never commit email addresses, keys, Apps Script web-app links, calendar IDs, or school/medical
details about the kids. Those live only in the family's Google accounts, the hub's Settings on
each device, and the claude.ai routine.

## What's here

Single-file pages, no build step, served by GitHub Pages from `main`
(https://sreeder2007-cyber.github.io/Morning-routine-/):

| File | What it is |
| --- | --- |
| `index.html` (+ duplicate `index`) | Paul's morning routine: timed steps, voice, ball jar. |
| `tracker.html` | Behavior log for the parents (separate project; leave alone unless asked). |
| `hub.html` | **Family Hub**: Skylight-style wall display for an Android tablet (and phones). |
| `hub-script.gs` | Google Apps Script backend. Each parent pastes it into their own account and deploys it as a web app. |
| `hub-manifest.json`, `hub-icon.svg` | Install-to-home-screen for the hub. |
| `README.md` | Family-facing setup and feature docs. Update it with every user-visible change. |

Branch `calendar-board` / PR #8: "My Daily Calendar" (`calendar.html`, recorded voice in `voice/`),
a magnetic-board-style page for Paul and Ellie built by another session in Oct 2026. **Still open,
undecided.** It reads `hub.cfg` (`kidName`), `hub.data` and `hub.wx` from the hub's storage and keeps
its own children list (`my-daily-calendar:kids`).

## Family and preferences

- Scott (repo owner; first person in the hub's Settings, so his script holds the shared data),
  Carolyn (wife), Paul (kindergarten, Albuquerque Public Schools), Ellie. Time zone America/Denver.
- Dinner-only meal planning; planner weeks run **Friday–Thursday**. Carolyn's old Apple Note
  format is supported by "Import from the Notes app".
- Calendar shows **3 days** by default. Kids' view: big pictures, one or two words, read aloud.
- School-dates routine runs **once a day**, early morning.
- Scott **batches Apps Script updates**; don't push him to redeploy for every change.
- Workflow he likes: build → test in headless Chromium → push → **ask** "open and merge the PR?"
  → after merging, confirm GitHub Pages serves it. Explain things plainly; he's not a developer.

## How the hub works (hub.html + hub-script.gs)

- Everything runs in the browser. Settings live in `localStorage` per device: `hub.cfg`
  (validated by `cleanCfg`), cached data `hub.data`, weather `hub.wx`/`hub.geo`. Devices are set up
  with a **setup link** (`#setup=` base64 of the config, keys included); an iPhone Home Screen app
  needs "Paste a setup link" because its storage is separate from Safari's.
- Each person's script: `doGet?key=&parts=calendar,meals,list,photos,plan,kid,upcoming` and
  `doPost` actions `meals`, `list*`, `addEvent`, `upload`, `plan*`/`fav*`/`planImport`,
  `kidTasks`/`kidDone`, `photoSource`. Every request carries the key; `newKey()` rotates it.
- The **first** person's script holds the shared data: family list, dinner plan and favorites,
  kids' jobs, the Drive "Family Hub Inbox" for 📷 photos.
- **`SCRIPT_VERSION`** is in both files. Bump both whenever `hub-script.gs` changes; the hub shows
  "⚠ … Google script needs updating" when a deployed script is older. Features that need a newer
  script fall back to `localStorage` and move into the script later (`migrateLocal`).
- `addEvent` uses the Calendar advanced service if it's enabled (optional work-email invites,
  `sendUpdates=externalOnly`), otherwise falls back to `CalendarApp` and reports skipped invites.
  Work-hours rule: timed, Mon–Fri, overlapping the work day (default 8–17) → private, work emails as
  optional guests.
- Kids: `cfg.kids` = `[{id:'k1'…, name, avatar, school, color}]` (max 4; ids stable). Job ids carry
  the child (`k2-…`, `all-…` for everyone; unprefixed = first child); "everyone" jobs are ticked per
  child as `k1.all-…`. An event whose title names a child counts only for that child.
- Day type (🏫/🏠/💻): weekends, APS closures/breaks, "No school"/"Home day" events, virtual days.
- Weather: Open-Meteo by ZIP; five temperature bands drive colors and "What to wear".
- Security: CSP meta tag (add any new host there), settings PIN, everything escaped with `esc()`,
  setup links sanitized. Search engines told `noindex`.

## Outside the repo

- **School-dates routine** on claude.ai (Scott created it in the UI, with Gmail, Google Calendar
  and Google Drive connectors; daily 10:51 UTC). Reads new `@aps.edu` mail and Drive-inbox photos,
  adds 🏫 events to Scott's calendar with Carolyn as a guest, labels handled mail
  "Family Hub/Added", skips dates already on the APS calendar. Its prompt contains the family's
  email addresses, so it lives only in the routine. Agents can read and edit it but can't run it
  on demand (it wasn't created by an agent); Scott runs it from claude.ai/code/routines.
- Google Calendar is subscribed to the APS district calendar ("APS SY 2026-2027 Calendar"). It
  will need replacing with next school year's calendar.

## Current state (2026-12-24)

- `main` is live with the kids' view tabs (Paul + Ellie) and this file, on top of PR #9 (dinners
  on every screen, out-of-date script warning, + Add fix).
- Scott's deployed Apps Script is still the **2026-09-26** version (checked 2026-12-24): before the
  dinner planner, album, kids' jobs sync and long countdowns, so the hub shows the update warning.
  The update is the top open item. Two stray "Copy of Family hub" script projects in his Drive can
  be deleted.
- **Claude can't do the script update for him:** the Drive connector can't edit Apps Script
  projects (canEdit is false on them), and authorizing (`setup`) and deploying a new version only
  happen in Google's script editor. Walk him through it instead; the hub's ⚠ has the steps.
- The routine has been adding school events and deadlines every day since late September.

## Open items

1. Scott: batch Apps Script update (paste, run `setup`, new deployment version; optionally enable
   the Calendar advanced service for work invites).
2. Confirm whether Ellie goes to an APS school (Settings → Kids → "Goes to school").
3. Google Calendar setting: turn off auto-added Meet links (routine-made events get a stray one).
4. Decide on PR #8 (calendar board); if merged, consider having it read the hub's `cfg.kids`.
5. Carolyn: her own script and Settings entry; her phone via setup link.
6. Ideas not started: Now → Next picture schedule, pickup + who's driving, tonight's dinner on the
   kids' view, kiosk mode (Fully Kiosk Browser), next school year's APS calendar.

## Working here

- Develop on `claude/family-hub-system-lnlgib`. If its PR was merged, restart the branch from
  `origin/main`. GitHub GraphQL is refused: use `gh api` REST for PRs and merges.
- Test UI with headless Chromium: `python3 -m http.server 8765` in the repo, Playwright from
  `/opt/node22/lib/node_modules/playwright`, stub `script.google.com` and `api.open-meteo.com` with
  `page.route`. `localStorage hub.cfg = {demo:true}` gives sample data. Check for page errors and
  CSP violations at tablet (1280×800) and phone (390×844) sizes.
- Test Apps Script logic in Node with mocked globals (`PropertiesService`, `CalendarApp`,
  `Utilities`, `UrlFetchApp`), and `node --check` a copy of the `.gs`.
