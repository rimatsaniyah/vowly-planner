# Vowly-Planner

A warm, self-guided wedding planning workspace for couples going from a year or more out to the wedding day without a Wedding Organizer. Available in Bahasa Indonesia and English.

Everything is in one file, `index.html`: no build step, no dependencies, and no network requests (fonts and illustrations are embedded).

## Use it

Open `index.html` in a browser, or publish it with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## What's inside

- **Home**: live countdown, next tasks, daily tip
- **Timeline & Checklist**: 31 starter tasks, by month or by phase. Pick any start date, up to 48 months before the wedding, and the tasks spread from there to the day
- **Budget & Cash Flow**: separate plans for the wedding day and after the wedding, estimate vs. deal price, who pays what, payments, due dates, hidden costs, emergency fund
- **Vendors & PIC**: searchable list grouped by category, Plan A/B/C, quotes, contracts, and family/friend roles for the day
- **Guests & Gifts**: invitations and pax counted separately, plus a log of cash and gifts received
- **Inspiration & Playlist**: notes with images, colour palettes and links; songs for each moment
- **Settings**: couple profile, avatars or photo, four colour themes, language, currency, backup

## Your data

Data stays in your browser on your device: text in `localStorage`, note images in IndexedDB. Use **Settings → Export JSON** to back it up (images included) or move it to another device. Backups from the first version still import. Vowly reminds you to back up after a lot of changes.

To switch on the Instagram and email icons in the footer, fill in `LINKS` in the script section of `index.html`.

Embedded fonts: Ibarra Real Nova, Karla, Pinyon Script and Nanum Pen Script (SIL Open Font License 1.1).
