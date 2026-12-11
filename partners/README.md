# links.kiripost.com/partners — Kiripost insights page

Static page for PR clients and funders. All figures live in `data.json`; the page reads it when it loads.

## Files

```
partners/
  index.html   page, styles and script (English)
  data.json    every figure, the enquiry contacts, and which figures appear where
  assets/      Kiripost logos (navy for light backgrounds, white for navy)
  README.md    this guide
```

## Before publishing

1. In `data.json` › `contact`, type the enquiry email and the Telegram username (without @). While empty, the buttons show "to be added".
2. In `index.html`, replace both `G-XXXXXXXXXX` with the kiripost.com GA4 Measurement ID.
3. Fill in the three yellow "Trust and standards" placeholders in `index.html`, and remove the line "Placeholder: add Kiripost's policy…".
4. Optional: add the licensed PP Mori web fonts as `assets/fonts/PPMori-Regular.woff2` and `assets/fonts/PPMori-SemiBold.woff2`. Without them the page uses the system font.

## Upload (same as /traffic/)

In the kiripost-links GitHub repo: Add file › Upload files, drag the whole `partners` folder in, Commit. Cloudflare publishes it at links.kiripost.com/partners/.
To update figures later, upload only the new `data.json`.

## Live figures from the Top 5 system

The page can read its numbers straight from the Top 5 Annual file and the Kiripost YouTube export sheet through a small web app, the **Kiripost insights feed** (`kiripost_insights_feed.gs`). Set it up once:

1. Signed in with the Top 5 work account, go to script.google.com › New project, and name it "Kiripost insights feed".
2. Paste `kiripost_insights_feed.gs` into Code.gs. Project Settings › tick "Show appsscript.json" and paste `kiripost_insights_feed_appsscript.json` (read-only Sheets access).
3. Run `testFeed` once and approve. View the log: it should list every figure.
4. Deploy › New deployment › type Web app · Execute as: Me · Who has access: Anyone › Deploy. Copy the Web app URL (ends in /exec).
5. Paste it into `data.json` › `live_url` and upload `data.json`.

From then on the page shows the latest figures each time it is opened (cached for 3 hours). It always uses the newest "Dashboard YYYY" tab, so in January it moves to the new year by itself once that year's dashboards are built. If the feed can't be reached, the page shows the values in `data.json`.

After you change the feed's code, use Deploy › Manage deployments › Edit › Version: New version, so the URL stays the same.

## Scrolly and artwork

The "Our reach" section is a scrolly on a night-navy background: the artwork (`assets/scrolly-art.html`) stays on screen while five steps scroll past.

1. A digital newsroom: the Kiripost front page loads on the tablet.
2. Read across Cambodia: the dot map lights up and "Phnom Penh" pops out of the screen.
3. Followed from abroad: dotted lines and US, Singapore and Australia labels pop out.
4. On every platform: the phone slides in; the four figures (website, two Facebook Pages, YouTube) count up next to their icons.
5. Call to action with the enquiry buttons.

- Step text lives in `data.json` › `scrolly`. `{id}` inserts a figure with its source number, `{id:label}` its label, `{id:range}` its date range. `figs` lists the figures shown with icons in a step (`web`, `social` or `video` icon). `art` is the layer level (1–5).
- Readers whose devices ask for reduced motion see the finished artwork without animation or counting.
- The artwork is made with `tools/gen_scrolly.py`; the share thumbnail `assets/og-partners.png` uses the same design. The lines show direction only, not distance.

## Monthly update

Each figure in `data.json` has `value`, `metric`, `platform`, `from`, `to`, `source`, `note` and `refresh`.

- `refresh: "live-feed"` = the number comes from the insights feed when `live_url` is set. Nothing to do; optionally copy the latest values into `data.json` now and then so the fallback isn't too old.
- `refresh: "manual"` = type it yourself (Instagram until it is added to the feed, partner example).
- Change `updated` at the top to the date you updated it.
- `display` overrides how a figure is shown (used for percentages). `placeholder: true` shows the card as "coming".
- Instagram: fill `ig_placeholder` (and set `placeholder` to false) once the Instagram pull is done.
- Partner example (Wing Bank Money Matters): stays hidden until `partner_proof.show` is set to `true`, which should only happen with the partner's agreement.

Rules: use each platform's own metric name, give a date range, and never add figures from different platforms into one total.

## GA4 event

Clicks on the enquiry buttons send `enquiry_click` with `method` (email / telegram) and `position` (top / closing). To report on them, register `method` and `position` as event-scoped custom dimensions in GA4 (Admin › Custom definitions).

## Khmer version (later)

Copy `index.html` to `partners/km/index.html`, translate the page text, set `<html lang="km">` and `const LANG = 'km'`, change `data.json` to `../data.json` and the asset paths to `../assets/`, and add `label_km`, `name_km`, `kind_km` and `note_km` to `data.json`. Use គិរីផូស for Kiripost in Khmer text.

## Page motion (December 2026 update)

- **Top bar:** plain text "Partner with Kiripost" and section links, no logo. It stays at the top while you scroll and underlines the section you are in.
- **Moving wall (hero):** a tilted wall of cards drifting slowly behind the headline, with a Pause button. The cards come from `wall.cards` in data.json:
  - `story`: a real Kiripost headline and its section (optional `style`: bars, line or map adds a small chart);
  - `figure` / `video`: shows a figure from the figures list (updates with the live feed);
  - `khmer`: a Khmer headline.
  Edit, add or remove cards there; keep headlines exactly as published.
- **Highlighted words:** the cyan blocks sweep in on load ("readers", "Cambodia", "Let's talk.").
- **Big numbers** under the hero count up when they come into view.
- **Our reach:** the scrolly is unchanged.
- **Audience:** cards fade in; rings, bars and people icons animate; numbers count up.
- **Platforms:** list on the left, an example phone screen on the right that changes as each platform reaches the middle of the screen (phone hidden on mobile).
- **Sources** are folded under "Sources: how we count"; tapping a footnote number opens them.
- Visitors who turn on "reduce motion" get the page without movement (wall paused).
- **Glass look:** panels, cards, buttons and the top bar are frosted see-through glass with rounded corners and a soft light edge, over a dark page with slowly drifting blurred Kiripost blues (the `.bgfx` layer). The theme is one block at the end of the styles in index.html, marked "Glass theme"; delete that block to go back to the light version.
