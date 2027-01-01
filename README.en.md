# strange2000.github.io — personal landing page

<p align="center">
  <img src="assets/og-image.png" alt="Twelve project cards for 陌生壬 · strange2000" width="100%">
</p>

<p align="center">
  <a href="README.md"><img alt="用中文阅读" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-30363d?style=for-the-badge&logo=googletranslate&logoColor=white"></a>
  <a href="README.en.md"><img alt="Read in English" src="https://img.shields.io/badge/ENGLISH-2f81f7?style=for-the-badge&logo=googletranslate&logoColor=white"></a>
</p>

A single static page — my front door on GitHub: **when I hit a bug, I chase it down** — evidence from logs, databases and binaries, written so it can be re-run, then reported upstream.

Live: <https://strange2000.github.io/>

---

## What this is

`index.html` is the whole site: no build step, no backend, no dependencies. Pushing to `main` publishes it through GitHub Pages. The page contains:

- a short intro and my "three rules for reporting an issue" (read-only forensics / controlled experiment / a minimal fix);
- "What I'm working on" — twelve project cards, each with a thumbnail linking to its repository;
- system-following light/dark theme via `prefers-color-scheme`.

## Preview locally

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Layout

| Path | Purpose |
|---|---|
| `index.html` | The page itself, including og/twitter share tags |
| `assets/*.png` | Twelve project-card thumbnails + `og-image.png` (the share preview) |
| `README.md` / `README.en.md` | This document |

## Projects listed

awesome-dsh · dsh-repro · mneme-dual-boot · dsh-tight-sidebar · resource-search-lite · link-tidy · reading-density · bark-icons · bob-mimo-tts · pot-mimo-tts · sayit-workbuddy2api-asr · koe-tts-panel

Each project's write-up lives in its own repository; this page is only the index.

## License

MIT — see [LICENSE](LICENSE).
