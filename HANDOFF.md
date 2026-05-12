# Handoff — Bispingen Trip Dashboard

You're picking up a static HTML trip-planning dashboard for a 4-family Germany trip in August 2026. The site is already live on GitHub Pages. The most recent local change adds real photos to every activity card, but **that change is not yet committed to GitHub** — that's the first thing to do.

## The repo

- **GitHub repo:** https://github.com/ofermehulal/bispingen-trip
- **Live site:** https://ofermehulal.github.io/bispingen-trip/
- **Owner:** ofermehulal (the user)
- **File:** single `index.html`, no build step, self-contained HTML/CSS/JS

Clone it:
```bash
git clone https://github.com/ofermehulal/bispingen-trip.git
cd bispingen-trip
```

## What's already on GitHub (live)

The currently-deployed version has:
- Hero header with trip dates and rhythm (Aug 13–28, 2026)
- "The crew" strip — 4 family cards
- Hand-drawn SVG map of north/central Germany with route line to Frankfurt
- **6-track activity menu** with filter pills:
  - `resort` (no driving) — 5 activities
  - `group` (whole-family outings) — works for everyone, 2-12yo
  - `hiking` (sister + Roni & Dani only)
  - `theme` (theme parks / cool stuff)
  - `toddler` (Dana + Yali & Arielle only)
  - `grand` (grandparents-solo cultural day trips)
  - 26 activities total
- Food layer — group dinners in/out, local specialties, Ofer's foodie picks
- 3-day road trip plan (Aug 26–28: Bispingen → Hann. Münden → Kassel → Sababurg → Frankfurt)
- Practical tips section

## What's in the local file but NOT yet on GitHub

The local file at `outputs/bispingen-trip-dashboard.html` (in Cowork's working folder) has these additions vs. what's live:

1. **Real photos on every activity card** — pulled from Wikimedia Commons. Each activity object now has an `img` field; card layout was reworked to have a 150px-tall image header with `object-fit: cover`, then a `.card-body` wrapper around the rest.
2. **Five reused image constants** at the top of the `<script>` block (`IMG_HEATH`, `IMG_SHEEP`, `IMG_ISERHATSCHE`, `IMG_PLAYGROUND`, `IMG_CYCLING`) — used for activities that don't have their own Wikipedia photo (e.g. Höpen, Totengrund, Schäfertanz, BALUBA, etc.)
3. **`onerror` fallback** on each `<img>` to hide broken images gracefully.

**Your first task:** Get this updated file into the repo. Three options:
- `git add . && git commit -m "Add photos to activity cards" && git push`
- Edit `index.html` on GitHub web → paste new contents → commit
- Copy `bispingen-trip-dashboard.html` → `index.html` and push

The local file is on the user's machine here — they'll point you to it or you can ask them to share it:
`~/Library/Application Support/Claude/local-agent-mode-sessions/.../outputs/bispingen-trip-dashboard.html`

Once pushed, verify the live site refreshes within ~1 minute and that the images actually render.

## Trip context (so you don't have to re-ask)

**The trip:**
- 4 families, 14 people total
- Aug 13–28, 2026 in Germany
- Aug 14–25: based at Center Parcs Bispinger Heide (Lüneburg Heath)
- Aug 26–28: road trip to Frankfurt, fly home from FRA at 10:55 on Aug 28
- Only Ofer's family flies in/out (TLV–FRA via El Al). Other families have their own flights.

**The families:**
| Family | People | Vibe |
|---|---|---|
| Grandparents | 2 adults | Cities, museums, sites · solo trips OK |
| Older sister + family | 2 adults + Roni (12), Dani (9) | Hiking, nature, real walks |
| Ofer + Maya | + Shira (8), Noa (5) | Cool stuff · food · open to anything |
| Dana + family | 2 adults + Yali (5), Arielle (2) | Easy days, short outings, naps |

**Road trip composition:** 10 people, two cars. Ofer's family + grandparents + older sister's family. **Dana's family does NOT do the road trip** (toddler).

**User preferences/decisions already locked in:**
- Format: **menu / track, not day-by-day**. Don't assign specific dates to Bispingen activities.
- Departures from house: **no earlier than 10:00**.
- Breakfast always at the house.
- Group dinners: some in (cooking), some out.
- Heide Park = whole-family day.
- No vetoes on activities.
- No need for detailed Frankfurt layover plans.
- User personally loves food → keep food layer separate, woven with care.

## Architecture / how the file is structured

`index.html` is one self-contained file (~35 KB):
- All CSS inline in `<head>`
- All JS inline in `<script>` at end of `<body>`
- No external libraries. No build step.
- Data lives in two JS objects in the script: `tracks` (6 categories) and `activities` (26 cards with `name, track, drive, tags, desc, tip, img`)
- `render()` produces card HTML from `activities`
- Filter state persists in `localStorage` under key `bispingen-filter`

To add an activity: append an object to the `activities` array.

## Known issues / things worth polishing

1. **Image quality varies** — some cards use generic Wikipedia images because the specific place doesn't have a good public photo. The "weakest" substitutes are:
   - `IMG_PLAYGROUND` (used for Daily kids' activity, BALUBA, Bispingen playground) — a generic playground photo
   - `IMG_CYCLING` (used for Bike rental, Heath bike loop) — an Olympics cyclist, not exactly "family cycling"
   - Ralf Schumacher Kart Center → generic karting photo from Wikipedia
   - Höpen Schneverdingen → uses generic Lüneburg Heath photo (no specific Höpen photo found)
2. The road trip 14-person dinner reservations aren't booked yet.
3. Kassel hotel for Aug 26 night not booked.
4. Frankfurt airport hotel for Aug 27 night not booked.
5. Rental cars not booked.
6. Heide Park tickets not bought (user wants to book online a day ahead).

## Suggested next steps (user might ask for any of these)

- **Booking helpers**: scaffolded booking checklist with links to each restaurant/hotel.
- **Better photos**: search Wikimedia Commons directly for missing places (`Wildpark Lüneburger Heide`, `Bispingen` town, `Höpen Schneverdingen` aren't well-covered).
- **Add custom domain**: `bispingen-trip.<something>` via GitHub Pages settings.
- **Multi-page**: split into Bispingen / Road trip / Food sub-pages if it grows.
- **PWA / offline**: add a service worker so it works on phone with no signal during the trip.
- **i18n**: Hebrew toggle (the family is Israeli — Ofer, Maya, sisters).
- **Trip journal**: post-trip section where they upload actual photos.

---

## Kickoff prompt for Claude Code

Paste this into Claude Code after `cd`-ing into the cloned repo:

> I'm continuing work on a static HTML trip dashboard for a family Germany trip in August 2026. Read `HANDOFF.md` in this repo for full context — it covers what's already built, the family/trip details, decisions the user has already made, and outstanding work.
>
> Site is live at https://ofermehulal.github.io/bispingen-trip/. Single self-contained `index.html`, no build step.
>
> **Immediate first task:** I have an updated version of `index.html` locally that adds real Wikimedia photos to every activity card but it hasn't been committed yet. I'll paste the file contents in my next message — please replace `index.html` with that content, commit with a clear message, and push. Then verify the live site renders the images correctly (you can `curl` the site or just confirm the file got pushed and remind me to check).
>
> After that, ask me what to work on next from the "Suggested next steps" list in `HANDOFF.md`, or anything else I have in mind.

---

*Generated mid-build from Cowork mode. See git history for prior commits.*
