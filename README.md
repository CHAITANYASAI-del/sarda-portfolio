# Sarda's portfolio

A one-page, hand-illustrated portfolio: hero, about, work (four case-study books), what I do, testimonials and contact.

The whole site is `index.html`, with its images and fonts in `assets/`.

## Run it locally

```bash
npm install
npm start
```

Then open http://localhost:3000

## Deploy

Any static host works; there is no build step. With Vercel:

```bash
npx vercel --prod
```

## Other files
- `hero/` holds older versions of the page; `bookshelf/` an early standalone bookshelf; `screenshots/` design-review shots. None of them are linked from the site.
- `assets/fonts/` holds Geist and Geist Serif (by Vercel, SIL Open Font License, see `Geist-OFL.txt`), so they are fine to deploy.
- `fonts/` holds the old Advercase demo font. The page no longer uses it; it is personal-use only and is not committed.

## Case studies
- Valentine with Zepto
- Trial to paid conversion 8% to 35% (Professor Curious)
- Skill Proof
- Reimagining Mock Exam to Bring 2x Daily Users (ZuAI)
