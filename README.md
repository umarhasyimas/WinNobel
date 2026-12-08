# WinNobel

A static, client-side fictional award and newsroom generator. Built with plain HTML, CSS and JavaScript.

> **Parody notice:** WinNobel is fictional and is not affiliated with, endorsed by, or connected to the Nobel Foundation. All awards, institutions, news reports, statistics, research papers, quotations and prize money are invented.

## Features

- Fictional award nomination and instant committee decision
- Canvas-rendered fictional television news graphic
- Upload a photo and compose it into the news graphic
- PNG and JPG export for the broadcast graphic
- Fictional news article and interview quotation generator
- Acceptance speech generator
- Fictional research paper generator
- Printable-style fictional certificate PNG
- Local Hall of Fame using browser LocalStorage
- Multiple fictional broadcaster identities
- Responsive layout; no build step and no required API keys

## Run locally

Open `index.html` in a modern browser. For best results, serve the folder using a local static server, such as Python's built-in server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the GitHub repository.
4. Use these build settings:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `/` (repository root)
5. Deploy.

Every push to the configured production branch can trigger a new deployment.

## Data and privacy

- No account or server is required.
- Nomination details and uploaded photos are processed in the browser.
- The Hall of Fame is stored in the visitor's own LocalStorage. It is not a shared public leaderboard.
- Clearing browser site data may remove the local Hall of Fame.
- Uploaded photos are not sent to a server by this project.

## Current limitations

- News copy and statistics are generated locally from built-in templates; no AI service is called.
- The photo is placed into the broadcast graphic, but the article and other text outputs remain text-based.
- The certificate export is drawn independently as a PNG.
- LocalStorage is browser-specific and device-specific.

## License

See `LICENSE`.
