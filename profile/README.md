# Aemon

We build tools that turn video and audio into text, video into still frames, and public job boards into rows, for your code, AI agents and automations.

The Apify link in the header of this profile uses our referral code; if you sign up through it, we get a share at no extra cost to you. The links below are plain links.

## Code examples

[**transcript-examples**](https://github.com/aemon-cz/transcript-examples): Node.js scripts that transcribe the Reels listed in a scraper's dataset and save the rows as JSON and CSV, then turn those rows into subtitle files and a prompt for an LLM. The subtitle script works offline and needs no account.

[**ats-jobs-alert**](https://github.com/aemon-cz/ats-jobs-alert): a GitHub Actions workflow that saves the new job openings of the companies you name (Greenhouse, Lever and Ashby job boards) as CSV and JSON every day, through our ATS Jobs Scraper Actor.

[**video-frames-vision**](https://github.com/aemon-cz/video-frames-vision): a Node.js script that takes still frames of a video with our Video Frame Extractor Actor and gets one description per frame, with its time in the video, from a vision model (Claude by default; the model call is one small module you can swap).

## The tools behind them

The transcripts, frames and job rows come from Actors we publish on [Apify](https://apify.com/aemon): you can run one from the browser, the API or an automation tool.

| Tool | What you get |
|---|---|
| [Instagram Reels Transcript](https://apify.com/aemon/instagram-reels-transcript-scraper) | Transcripts of public Reels and video posts without an Instagram login: text, timestamps, SRT subtitles, on-screen text, an AI hook and summary, plus likes, views and publish date |
| [Audio File to Text](https://apify.com/aemon/audio-file-to-text) | MP3, WAV, M4A, FLAC, OGG or MP4 from a link into a transcript with timestamps, with SRT or VTT subtitles if you want them |
| [Podcast to Text](https://apify.com/aemon/podcast-audio-to-text) | An Apple Podcasts or Spotify link, an RSS feed or an MP3 address into a transcript with timestamps, SRT subtitles, an AI summary and chapters |
| [Social Media Video to Text](https://apify.com/aemon/video-to-text-for-ai) | Instagram, TikTok, X, Facebook and YouTube videos into transcripts with timestamps, with on-screen text, an AI summary and translation as options |
| [ATS Jobs Scraper](https://apify.com/aemon/ats-jobs-scraper) | The open jobs of companies on Greenhouse, Lever and Ashby, or a search of thousands of company boards by keyword, one row per job; only new jobs on a schedule for the companies you name |
| [Video Frame Extractor](https://apify.com/aemon/video-frame-extractor) | Still frames of TikTok, Instagram, Facebook, X and MP4, MOV or WebM videos as JPG, PNG or WebP images, one row per frame with its time and an image link, ready for a vision model |

Current prices are on each tool's Pricing tab on Apify.

---

Aemon is based in the Czech Republic.
