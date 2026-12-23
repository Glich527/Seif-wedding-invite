# Clara & Theo — Indie Retro Cinema Wedding Invitation

An interactive, Wes Anderson–inspired **Retro Cinema / Ticket Stub** wedding invitation website connected directly to **Google Sheets** as a free database.

## Highlights
- **Wax-Seal Air-Mail Envelope** — Animated opening gate on load with tactile Web Audio wax pop.
- **Retro Cinema Marquee Hero** — Symmetrical pastel frame, postage stamp, 35mm couple still, and live countdown timer.
- **Three-Reel Story & Dress Code** — Chapter tickets (`ACT I • II • III`) plus Garden Cinema Pastel swatches.
- **Interactive Polaroid Wall** — Washi-taped 35mm frames with handwritten captions and a keyboard-navigable lightbox.
- **Spinning Vinyl Player** — Floating 7" vinyl record dock playing a built-in warm lo-fi indie waltz (or swap in your own MP3).
- **RSVP Ticket Booth → Secret Location Reveal** — Guests enter their name, add anyone coming with them (+1s / full party), watch the live `ADMIT XX` stub update, and **submit to stamp their ticket & unlock the secret venue**, entry code, Google/Apple Maps links, copy-address button, and `.ics` calendar invite.
- **Private `/admin` Box Office** — Password-protected guest list dashboard (`#/admin` or footer link) with headcount totals, search/filters, CSV export, and live Google Sheets sync.

## Customize Everything in One File
Open [`src/config/wedding.ts`](src/config/wedding.ts) to edit:
- Bride & groom names, date, time, countdown target
- Secret venue name, address, entry code, parking notes, Google/Apple Maps links
- Story acts, dress code swatches, evening schedule
- Vinyl track title / custom MP3 URL (`./audio/our-song.mp3`)
- Google Sheets Web App URL (`googleSheetsWebAppUrl`)
- Private admin passcode (`adminPasscode`, default: `cinema2027`)

Replace photos by dropping your own images into `public/images/` (`hero-couple.jpg`, `polaroid-cafe.jpg`, `polaroid-scooter.jpg`, `polaroid-dinner.jpg`).

## Connect Google Sheets (5 Minutes, Free)
Follow [`google-sheets/SETUP_GUIDE.md`](google-sheets/SETUP_GUIDE.md) and paste [`google-sheets/Code.gs`](google-sheets/Code.gs) into **Extensions → Apps Script** on a new Google Sheet.

## Local Development & Build
```bash
npm install
npm run dev      # Start local dev server
npm run build    # Production bundle in dist/
```
