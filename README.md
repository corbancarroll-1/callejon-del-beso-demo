# Callejón del Beso Bakery: demo website

Concept site for **Callejón del Beso Bakery**, 2021 N Mays St Ste 500, Round Rock, TX 78664, (512) 937-5710.
Live: https://corbancarroll-1.github.io/callejon-del-beso-demo/

## The pitch
Only Facebook and Instagram, no website. Custom cakes are their highest-margin item and there is no way to request one online. This site adds the priced pan dulce board, all-day breakfast menu, the story behind the name and a cake request form.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.6★/68, hours (Mon–Thu & Sat 6–8, Fri 6–7, Sun closed) | Google Maps + Shop the Rock article (Oct 2025) |
| All pan, taco and torta prices | The bakery's wall menu (Google Maps photo) |
| Cookies, cake slices, bolillos prices | **Blank on the wall**: page says Ask |
| Owners Juan Carlos & Yolanda Naranjillo, 20+ years baking, opened Aug 30 2025, name legend | Shop the Rock article |
| Cake lead time (3 days) | **Guess** |
| Photos | Google Maps (several look owner-posted) |

Look: Playfair Display + Mulish, oxblood / concha pink / gold, arch-shaped frames like the alley.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
