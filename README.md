# JFK document scraper

A small web app that finds every PDF linked on a page, downloads them, and packs them into zip files. I built it
to collect the 2,300+ PDFs of a government records release, which was not practical by hand.

## Run it

Needs Node.js 20.

```bash
npm install
npm run dev     # then open http://localhost:5000
```

Paste the address of a page, scan it, then download everything or a range. You set how many PDFs go in each zip.
Scans, jobs and settings are kept in memory, so they reset when the server stops.

## How it works

| File | Job |
| --- | --- |
| `server/scraper.ts` | Fetches the page and collects its PDF links with Cheerio |
| `server/downloader.ts` | Downloads the files |
| `server/zipper.ts` | Writes the zip archives |
| `server/routes.ts` | The API used by the page |
| `client/` | React interface |
