# Tweet Video Saver

Paste or share a Twitter/X link and save the video. It is a single web page that installs on Android, with no server, account or API key.

**Use it:** https://tom-raf.github.io/twitter-downloader/

## Install on Android

1. Open the link above in Chrome.
2. Tap ⋮ → **Add to Home screen** → **Install**.
3. In the X app, tap **Share** on a tweet and pick **Video Saver**.

You can also paste a link into the page in a desktop or mobile browser.

## How it works

1. The page reads the tweet ID from the link.
2. It asks the public [FxTwitter](https://github.com/FxEmbed/FxEmbed) API for the tweet's video addresses.
3. It downloads the highest-bitrate MP4 straight from `video.twimg.com`. Buttons offer the smaller sizes.

If a tweet has several videos, the page lists them and you choose.

## Limits

- Videos from private accounts do not work.
- Lookups stop working if FxTwitter is down or changes its API.
- Each video is held in memory while it downloads, so very long videos may fail on a phone.

## Privacy

The page has no tracking and stores no history. FxTwitter sees which tweet you look up, and X's video server sees the download. The fonts load from Google Fonts.

## Run locally

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open http://localhost:8765. There is no build step. All the code is in `index.html`, and pushing to `main` updates the live page.

Only save videos you have the right to use. This project is not affiliated with X or FxTwitter.
