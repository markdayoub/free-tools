# Free tools I use

Every free tool behind my videos, voiceovers, images and edits, with a link and what it does. Each open-source one is forked into this account, so the code lives here too and not just as a bookmark.

Last updated: 12 December 2026.

## Open source, forked here

| Tool | What I use it for | Upstream repo | Licence | My fork |
|---|---|---|---|---|
| Wan 2.2 | AI video: image-to-video and text-to-video clips (kids channel episodes, explainer animation) | [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | Apache-2.0 | [fork](https://github.com/markdayoub/Wan2.2) |
| Kokoro | Text-to-speech voiceovers (model: Kokoro-82M) | [hexgrad/kokoro](https://github.com/hexgrad/kokoro) | Apache-2.0 | [fork](https://github.com/markdayoub/kokoro) |
| edge-tts | Earlier text-to-speech voiceovers | [rany2/edge-tts](https://github.com/rany2/edge-tts) | LGPL-3.0 (MIT for `srt.py`) | [fork](https://github.com/markdayoub/edge-tts) |
| FFmpeg | Cutting, joining, encoding, subtitles, resizing for YouTube and TikTok | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | LGPL-2.1-or-later (GPL for some optional parts) | [fork](https://github.com/markdayoub/FFmpeg) |
| Pillow | Caption rendering and image processing, with Python and numpy | [python-pillow/Pillow](https://github.com/python-pillow/Pillow) | MIT-CMU (Pillow licence) | [fork](https://github.com/markdayoub/Pillow) |

## Free, but not open source (links only)

| Tool | What I use it for | Link | Limit |
|---|---|---|---|
| Google Flow (Veo 3.1 Lite) | Highest-quality AI video clips, 8 s at 720p, animated from stills | https://labs.google/flow | free tier, about 50 credits a day |
| Hugging Face Spaces | Runs Wan 2.2 and other video models in the browser | https://huggingface.co/spaces | free GPU quota, resets daily |
| Wan 2.2 first/last frame Space | Turns a start photo and an end photo into one moving clip | https://huggingface.co/spaces/multimodalart/wan-2-2-first-last-frame | free, queue can be long |
| aifree.video | Free hosted Wan 2.2 text-to-video runner | https://aifree.video | free daily runs |
| wan2.video | Wrapper page for the first/last-frame Space | https://wan2.video/wan2-2-first-last-frame | free |
| AI image generation | Generates the stills that feed the video models (one locked style prompt per video) | built into my assistant | not a public tool, nothing to fork |

## Also free, used for other work (links only)

- TradingView - chart sources for trade research: https://www.tradingview.com
- Moji Ninja - Japanese kana and kanji practice: https://moji.ninja

## How the pieces fit together

1. Stills: AI image generation, one locked style prompt so every scene matches.
2. Motion: Wan 2.2 (free, open source, forked here) or Veo 3.1 Lite in Google Flow for the key shots.
3. Voice: Kokoro for the finished voiceover; edge-tts was the earlier voice.
4. Assembly: FFmpeg for cuts, crossfades, captions burned in, resizing to 1080x1920 or 16:9, and the final encode. Pillow draws the captions.

## Notes

- Licences above are the upstream ones. Check the licence in each fork before reusing the code in something you ship.
- Free tiers change. The limits listed are what they were when this page was written.
