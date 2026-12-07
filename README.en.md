**English** · [中文](./README.md)

# chubbyskills (fork)

Agent Skills that capture Chinese-platform content into a local knowledge base. This repository is a fork of
[chubbyguan/chubbyskills](https://github.com/chubbyguan/chubbyskills): upstream's capabilities, installation,
platform status and documentation are the source of truth. This README **only records what the fork changes**.

## Differences from upstream

Upstream ships 14 skills plus a CLI. This fork only changes the capture layer; anything not listed here is
identical to upstream:

| Module | Change |
|---|---|
| Douyin capture | CDP only: headless Chromium in an anonymous ephemeral profile reads `aweme/detail`, so the share page and yt-dlp are no longer retried on every run |
| Douyin image posts | `/note/` and `/slides/` links work: text plus images localized into `<title>.assets/`, instead of failing as "not a video" |
| Zhihu capture | Answers (`/answer/`) and columns (`zhuanlan.zhihu.com/p/`) extract full Markdown + localized images in `<title>.assets/`; mixed text+video posts keep full prose and the video link; pure question URLs (`/question/<qid>` without `/answer/`) exit without writing files; pure videos and `/video/` / `/zvideo/` transcribe via `yt-dlp` + `SenseVoice-Small` |
| Desktop CDP fallback | `chubby_common/cdp.py` runs fast paths first and falls back to desktop `Edge`/`Chrome` + `websocket-client` with per-site local profiles (180s headed login/verify popup when headless fails), covering Bilibili subtitle anti-degradation, WeChat/Podcast login-free DOM gates, Zhihu, and `yt-dlp`/X cookie fallbacks |
| 14-in-1 bundle | `install_skill.py --bundle` installs all 14 workflows as a single `chubby` skill directory. Douyin capture is available through `chubby`. |
| New machine setup | `douyin-transcribe/scripts/bootstrap.py`: check, install, verify with a real link |

## 14-in-1 Unified `chubby` Bundle Install

```bash
git clone https://github.com/wiggins-kong/chubbyskills.git
cd chubbyskills
python3 tools/install_skill.py --bundle --clean-legacy --dest <your agent skills directory>
# Omit --clean-legacy on a fresh install; --clean-legacy removes legacy individual dirs while preserving nested .venv / venv
# Optional: --bundle-name <custom-name>
```

This creates a single `chubby/` skill with one root `SKILL.md`: `tools/chubby_ingest.py "<source>"` auto-detects URLs (plus BV IDs and local files) via `platforms/*.yaml` and routes to the matching capture script (or `tools/import_document.py`), with `--enrich` for post-capture summaries and tags. The 4 non-capture workflow guides remain in `references/` (`content-enrich.md`, `knowledge-base-management.md`, `learning-notes-automation.md`, `industry-intelligence-radar.md`) for on-demand loading. Individual skill installs (`python3 tools/install_skill.py --list` / `<skill> --dest ...` / `--all --dest ...`) remain supported and automatically bundle `chubby_common/` for every skill that imports it.

## Desktop-Only Chromium CDP Fallback

`chubby_common/cdp.py` targets desktop `Edge` / `Chrome` / `Chromium` (109+) + `websocket-client` with isolated per-site local profiles (never touching your daily browser cookies). It follows a **fast path first -> local per-site profile headless check -> 180s headed login/verification popup when needed** flow (set `BROWSER_BIN` for custom browser paths):

- **WeChat / Podcast (login-free DOM gate)**: When HTTP hits anti-bot checks or JS rendering is required, CDP runs with `require_login=False` and waits only for rendered article content (`div.rich_media_content`) or audio metadata/URL—no account login needed.
- **Douyin (anonymous ephemeral profile)**: Uses `ephemeral=True` headless Chromium to capture `aweme/detail` XHR directly without persisting cookies or popping a login window.
- **Bilibili subtitle anti-degradation**: Unauthenticated `yt-dlp` subtitle fetches can exit 0 silently without a `.vtt` file; before degrading to audio download + SenseVoice ASR, it retries subtitle fetch once with CDP-exported cookies.
- **Zhihu / X / `yt-dlp` platforms**: Zhihu uses headless CDP directly when a `zhihu` profile exists (or falls back from HTTP on `403`/`zse-ck`/login wall); `yt-dlp` (`bilibili`, `youtube`, `weibo`, `tiktok`) and `x-ingest` fall back to per-site CDP cookies or GraphQL XHR on auth/403/bot blocks.

## Douyin: start on a new machine

Install `chubby` as shown above, then check the capture environment from the installed `chubby/` directory:

```bash
python3 douyin-transcribe/scripts/bootstrap.py
python3 douyin-transcribe/scripts/bootstrap.py --probe "<a real Douyin link>"
```

Follow the [Douyin environment guide](./douyin-transcribe/references/runtime-setup.md) to set up and check the required dependencies, then use the same Python interpreter for capture:

```bash
python3 tools/chubby_ingest.py "<Douyin link or whole share blurb>" -o ./out
```

## Upstream documentation

General capabilities live in the original repository:

- Upstream README: [中文](https://github.com/chubbyguan/chubbyskills/blob/main/README.md) · [English](https://github.com/chubbyguan/chubbyskills/blob/main/README.en.md)
- [Installation](https://github.com/chubbyguan/chubbyskills/blob/main/docs/installation.md) · [Platform status](https://github.com/chubbyguan/chubbyskills/blob/main/docs/platform-status.md) · [Subscriptions](https://github.com/chubbyguan/chubbyskills/blob/main/docs/subscriptions.md) · [MCP](https://github.com/chubbyguan/chubbyskills/blob/main/docs/mcp-workflow.md)
- [Releases](https://github.com/chubbyguan/chubbyskills/releases) · [Changelog](https://github.com/chubbyguan/chubbyskills/blob/main/CHANGELOG.md)

The local `docs/` and `CHANGELOG.md` follow upstream; only the parts named in the table above differ.

## Related projects

- [chubby-recruitment-ops](https://github.com/chubbyguan/chubby-recruitment-ops): a recruiting operations plugin for Codex and Claude Code, by the same author.

## Usage limits

Capture skills are for personal study and research. Follow the source platform's terms, `robots.txt` and applicable
law; only save content you have the right to access. Do not use them for bulk scraping, commercial crawling,
redistribution or anything that infringes on others' rights. Original content remains the property of its authors.

Code is released under the [MIT License](./LICENSE), as is. The code license grants no rights to third-party content.

## About Chubby (upstream author)

The design, skills and documentation come from Chubby:
[X / Twitter](https://x.com/Chubbyguan) · [Jike](https://web.okjike.com/u/a876838d-d9a8-494b-9494-bb3410b77dd5) · [Xiaohongshu](https://www.xiaohongshu.com/user/profile/57c061626a6a696f5a70f9a8) · WeChat official account **关关不过**

This fork is maintained by [@wiggins-kong](https://github.com/wiggins-kong) and only covers the changes listed above.
