# Duty Limit Check

Static, offline-capable web app (`index.html`, `sw.js`, `manifest.webmanifest`, icons) served by GitHub Pages from `main`. Martin, a cabin manager, uses the live site on his phone.

## Workflow

- Never push straight to `main`: it is the live app. Make each change on its own branch and open a pull request for Annu to review and merge.
- When any file changes, bump `CACHE` in `sw.js` so installed copies refresh.
- Test at phone width (about 375px) and check the page never scrolls sideways.

## Product decisions so far

- Default duty limit 20h 30m, editable, remembered on the phone.
- The duty in progress is saved on the phone (localStorage, no database) so Martin can close the app and add delays later. "Start new duty" clears it after a confirm. Crew stay-or-leave decisions, which would need a database, are planned for V2.
- Delays after sign-on and medical time count towards duty.
- Time on duty so far is counted from sign-on using the phone's clock; "Still to come" fields hold only future time.
- Section order follows Martin's paper layout: Duty limit, Sign-on (sign-on and destination time zones), Flight, Extra time, Sign-off.
- Extra time is a short list of reason + duration rows. Every reason pushes the landing back except "After landing", which only pushes sign-off.
- Sign-off date and time fill in with the projected sign-off until Martin types the actual time. Its table shows "Projected" and "Total allowable" in both zones.
- Sign-off has its own time zone, defaulting to the destination. Time zone data comes from the phone's built-in `Intl` API.
- Fields fill themselves from what's entered higher up: departure date from the sign-on date (next day if departure is earlier in the day), landing from departure and flight time, sign-off from the projection, and flight time from "Your past trips" (each route remembers its last flight time).
- Projected sign-off is 30 minutes after engine shutdown (the projected landing), plus any "After landing" extra time.
- Annu chose a shared online database for storing duties (not built yet).
