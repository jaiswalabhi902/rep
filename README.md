# Sorry Tuba 💐

A little animated apology bouquet that blooms in sync with the last 50 seconds of a song.

## Files
- `public/index.html` — the bouquet app
- `public/ishq.mp3` — the song
- `wrangler.toml` — tells Cloudflare to serve the `public/` folder as a static site

## Deploy to Cloudflare
The Cloudflare project's deploy command is `npx wrangler deploy`.
Because `wrangler.toml` has an `[assets]` directory pointing at `./public`,
Wrangler now knows where the static files are.

```
npx wrangler deploy
```

## Run locally
Just open `public/index.html` in a browser, or:

```
npx wrangler dev
```
