# GitHub Download Accelerator v4.3.2

语言 / Languages: [简体中文](README.zh-CN.md) · **[English](README.en.md)** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md)

---

## 1. Overview

GitHub Download Accelerator is a cross-platform desktop tool written in Python + tkinter, built to solve the classic problem of accessing GitHub: connections that time out, transfers that crawl, and downloads that die halfway through.

The core idea is simple: **benchmark dozens of public GitHub file-proxy mirrors at once, then download through whichever one has the lowest latency and highest throughput.** It doesn't hard-code a single "good" mirror — the benchmark re-runs on every download, so it automatically adapts to different ISPs, different times of day, and different regions.

Starting with v4.3.2 it is no longer just a file downloader but a **repository backup tool**: give it a repo URL or an author name and it pulls the source archive, every Release asset, and a metadata snapshot into a local folder, giving you a complete offline copy before an account or repository disappears.

This build continues the widely trusted **v4.1.0** code line. **All mirror benchmarking and selection logic is inherited unchanged — not a single line modified.** Backup and resume capabilities are layered on top.

- Repository: <https://github.com/sunkaiwei-powershell/github-download-accelarate>
- Version: **v4.3.2**
- License: MIT

## 2. Key features

| Feature | Description |
|---|---|
| **92 public mirrors + direct** | 92 public GitHub file proxies plus a direct connection = **93 benchmarked routes** |
| **Single-round concurrent benchmark** | 20 worker threads, one round, results immediately; 50 KB sampled download measures real throughput, not just ping |
| **Live table updates** | Rows are written while testing, sorted by speed descending, ★ marks the active route |
| **Stop anytime** | Press "Stop test" to start downloading immediately with the current best route |
| **Live mirror switching** | Background re-benchmark every 12 s; switches automatically when a route is 30 %+ faster |
| **Exponential backoff reconnect** | 1.5 s → 3 s → 6 s → 12 s → 24 s, up to 5 attempts |
| **Resume across restarts** | Close the app, reopen it, finished files are skipped and partials continue via HTTP Range |
| **Full repository backup** | Source archive + all Release assets + metadata snapshot, **no Git installation required** |
| **Author-wide batch backup** | Enter an author name to back up every public repository they own, with a summary at the end |
| **Integrity verification** | Detects mirrors that ignore `Range` and truncated transfers, so files never silently corrupt |
| **Windows high-DPI aware** | Crisp UI on Windows 10/11 scaling |
| **Live download stats** | Downloaded size, speed, remaining size, and percentage refresh in real time |
| **No private dependencies** | No git, no self-hosted service — only public mirrors and the official GitHub API |

## 3. Supported inputs

| Input type | Example | Behaviour |
|---|---|---|
| Release asset | `https://github.com/user/repo/releases/download/v1.0/app.zip` | Downloads that single file |
| Raw file | `https://raw.githubusercontent.com/user/repo/main/README.md` | Downloads that single file |
| Blob link | `https://github.com/user/repo/blob/main/src/main.py` | Converted to Raw, then downloaded |
| Archive | `https://github.com/user/repo/archive/refs/heads/main.zip` | Downloads the archive |
| Repository | `https://github.com/user/repo`<br>`user/repo`<br>`https://github.com/user/repo.git` | **Full backup** of that repository |
| Author name | `some-user`<br>`https://github.com/some-user` | **Batch backup** of all public repos |

Press "Detect" to confirm how the input was parsed. The label will read either "Project full backup → download/repo-name/" or "Author page → back up all repositories".

## 4. Interface

Top to bottom, five regions:

1. **GitHub link** — enter a URL, repo, or author name; the "Detect" button validates the parse result.
2. **Save location** — choose the root output folder. Backups land in `<root>/download/<repo-name>/`.
3. **Mirror benchmark results** — five columns: mirror name / type / speed / latency / status. ★ marks the active route. "Stop test" sits below.
4. **Download statistics** — downloaded / speed / remaining / percentage, refreshed live; shows "Reconnecting…" while retrying.
5. **Download log** — every benchmark, route pick, switch, reconnect, skip, and failure, line by line.

At the bottom: "Smart download (auto-pick fastest)" and "Cancel".

## 5. Install & run

### Windows (recommended)

Download `GitHub-Download-Accelerator-v4.3.2.exe` and double-click. **No installer, no Python required.**

SmartScreen may warn about an unknown publisher on first launch — click "More info → Run anyway". The binary is not code-signed, which is normal for PyInstaller output.

### Linux (Ubuntu / Debian amd64)

```bash
sudo dpkg -i GitHub-Download-Accelerator-v4.3.2-linux-amd64.deb
# fix missing dependencies if prompted
sudo apt-get install -f
```

Then launch from the application menu or:

```bash
github-accelerator
```

### macOS

Build the DMG on macOS by running `build_macos.sh` (this build environment cannot cross-compile macOS artifacts). Then open the DMG, drag the app to Applications, and if Gatekeeper blocks it go to **System Settings → Privacy & Security → Open Anyway**.

### Run from source (all platforms)

```bash
pip install -r requirements.txt
python github_downloader.py
```

Requires Python 3.8+ with tkinter available (bundled on Windows; some Linux distributions need `sudo apt install python3-tk`).

## 6. Usage

### A. Download a single file

1. Paste a Release / Raw / Blob URL.
2. Choose the output folder.
3. Click "Smart download".
4. The benchmark starts and the table fills with speeds and latencies.
5. When it finishes (or when you press "Stop test"), the fastest route is used.
6. If a faster route appears mid-download, it switches automatically and logs the reason.

### B. Back up one repository

1. Enter `https://github.com/user/repo` or `user/repo`.
2. Choose the output folder.
3. Click "Smart download". The tool will:
   - fetch repository metadata → write `repo-info.json`
   - download the source archive zip → extract → strip the single top-level folder → place into `source/`
   - list Releases (drafts skipped, pre-releases kept) → download every asset of every release
4. A final summary reports completed files, failed files, and the failure list.

### C. Batch back up all repositories of an author

1. Enter an author name or profile URL.
2. Click "Smart download".
3. Public repositories are paginated (100 per page, up to 10 pages = 1000 repos).
4. **Only the first repository is benchmarked**; the resulting mirror ordering is reused for all remaining repos.
5. Each repository succeeds or fails independently — one failure never aborts the batch.

### D. Resume after a restart

Close the app at any time. On the next launch:

- The previous target and output folder are restored from `~/.gh_accel_state.json`.
- Click "Smart download" again and each file is classified:

| Situation | Handling |
|---|---|
| Size == size recorded by GitHub | Skipped, not re-downloaded |
| Size < recorded size | Partial file kept, resumed with HTTP `Range` |
| Size > recorded size | Treated as dirty, deleted and re-downloaded |
| `source/` already populated | Source download skipped |
| Connection dropped mid-transfer | Not marked complete; reconnect and resume |

## 7. Backup layout

```text
<output root>/
└── download/
    └── <repo-name>/
        ├── source/                     # Full source tree (single top folder stripped)
        │   ├── README.md
        │   ├── src/
        │   └── ...
        ├── releases/
        │   ├── v4.1.0/
        │   │   ├── RELEASE_NOTES.md    # Release body for that tag
        │   │   ├── GitHub-Download-Accelerator-v4.1.0.exe
        │   │   └── github-accelerator_4.1.0_amd64.deb
        │   └── v4.2.1/
        │       └── ...
        └── repo-info.json              # Metadata snapshot
```

`repo-info.json` stores: full name, description, default branch, primary language, topics, stars, forks, creation and update timestamps, homepage, license, and the backup timestamp — so you still know what the repository was even if it vanishes.

## 8. How it works

**1) Benchmark** — each mirror prefix is combined with the real target URL; a HEAD request measures latency, then `Range: bytes=0-51199` fetches 50 KB to measure real throughput. All 93 routes run concurrently in a 20-thread pool for a single round; results stream into the table sorted by speed.

**2) Route selection** — the top row becomes the active route. Pressing "Stop test" mid-benchmark starts the download immediately with whatever is currently fastest.

**3) Download** — streamed in 8 KB chunks. If the target file already exists and is smaller than the declared size, the request carries `Range: bytes=<bytes-present>-`.

**4) Live switching** — while downloading, a background re-benchmark runs every 12 s. If another route exceeds the current one by **1.30×**, the connection is closed, the written byte count recorded, and the transfer resumes on the new route with a Range header. Nothing you already downloaded is wasted.

**5) Verification**
- *Mirrors ignoring Range*: a `200` response to a Range request means a full-body reply. The tool switches to `wb` mode, overwrites from byte zero, and resets progress — preventing a full file being appended to a partial one.
- *Truncation*: if written bytes < declared total, the download is not complete; it enters backoff retry instead of being wrongly marked successful.
- *Overshoot*: if written bytes > declared total, the file is deleted and an error is raised.

**6) Backup** — source code is not obtained via `git clone`. Instead `archive/HEAD.zip` is fetched through the same mirrors and extracted locally, so **users need no Git** and the already-benchmarked mirror speeds are reused. Release assets are enumerated via the official API `repos/{user}/{repo}/releases`, which also provides exact byte sizes for later comparison and integrity checks.

## 9. Tunable constants

| Constant | Value | Meaning |
|---|---|---|
| `MAX_WORKERS` | 20 | Concurrent benchmark threads |
| `TEST_ROUNDS` | 1 | Benchmark rounds |
| `SPEED_TEST_SAMPLE` | 51200 B | Sample size (50 KB) |
| `HTTP_TIMEOUT` | 15 s | Per-request timeout |
| `BG_TEST_TIMEOUT` | 20 s | Background re-benchmark timeout |
| `BG_MONITOR_INTERVAL` | 12 s | Background re-benchmark interval |
| `SWITCH_SPEED_RATIO` | 1.30 | Switch only if 30 % faster |
| `MAX_RETRIES` | 5 | Maximum reconnect attempts |
| `RETRY_BASE_DELAY` | 1.5 s | Backoff base |
| `RETRY_MAX_DELAY` | 30 s | Backoff ceiling |
| `DOWNLOAD_CHUNK` | 8192 B | Streaming chunk size |

## 10. FAQ

**Some mirrors always show "connection error".** — Public mirrors come and go constantly. Unreachable ones are skipped automatically; a single working mirror is enough to download. If one happens to be fast for your ISP, simply let it stay on top.

**Why is there no `.git` history in the backup?** — The archive endpoint carries no history. Preserving full history would require `git clone --mirror`, which needs Git installed and a working git-protocol mirror. The design choice here is "guarantee you get the files first".

**Are Wiki and Issues backed up?** — No. v4.3.2 covers the source snapshot, all Release assets, and repository metadata only.

**"Failed to fetch release list" during backup.** — The unauthenticated GitHub API allows 60 requests per hour. With many repositories you may hit the limit; the tool then degrades to source-only backup and logs a warning. Re-run in an hour — completed files are skipped and only the missing assets download.

**Where is the macOS DMG?** — Not shipped in this release. Build it on macOS with `build_macos.sh`; the current environment (Windows + WSL) cannot cross-compile a usable macOS bundle.

**Does the app upload any of my data?** — No. Requests go only to the GitHub URL you supply (through mirror prefixes) and to the official GitHub API for repo/release metadata. The only local state file is `~/.gh_accel_state.json`, storing the last URL and output folder.

**Does cancelling lose downloaded data?** — No. Partial files stay at their final path and resume on the next run. Cancelling a batch aborts the queue and prints completed/failed statistics.

## 11. Build from source

```text
requests>=2.28.0
pystray>=0.19.5
Pillow>=9.0.0
```

**Windows**

```bat
build_windows.bat
```

Equivalent manual command:

```bat
"%LOCALAPPDATA%\Programs\Python\Python313\python.exe" -m PyInstaller --onefile --windowed ^
  --name "GitHub-Download-Accelerator-v4.3.2" --hidden-import pystray --hidden-import PIL ^
  --add-data "requirements.txt;." github_downloader.py
```

**Linux (DEB)**

```bash
chmod +x build_linux.sh && ./build_linux.sh
```

**macOS (DMG)**

```bash
chmod +x build_macos.sh && ./build_macos.sh
```

## 12. Known limitations

1. **No `.git` history** — archive-based backup only; use `git clone --mirror` if history is mandatory.
2. **No Wiki / Issues / PRs** — source snapshot, Release assets, and metadata only.
3. **GitHub API rate limit** — 60 unauthenticated requests per hour; large accounts may trigger it, in which case backup degrades to source-only.
4. **Public mirrors are volatile** — individual mirrors can die at any moment; the app skips them, but in rare cases all may be unavailable — retry later or use a proxy.
5. **macOS artifacts must be self-built** — `build_macos.sh` is provided; no pre-built DMG is shipped.
6. **Large repositories take time** — assets can be hundreds of MB; total time depends on the fastest mirror at that moment.

## 13. What's new in v4.3.2

**Added**

- **Full repository backup** from a repo URL: source archive, all Release assets, `repo-info.json`.
- **Author-wide batch backup**: paginates all public repositories and backs each one up, with a closing summary.
- **Resume across restarts**: state in `~/.gh_accel_state.json`; targets restored on launch, completed files skipped by size, partials resumed.
- **Extended URL parser**: recognises repository and author inputs, including `.git` suffixes, `user/repo` shorthand, and trailing slashes.

**Fixed**

- **Mirrors ignoring Range corrupted files** — a `200` reply to a Range request now triggers overwrite-from-zero with progress reset.
- **Truncated transfers marked complete** — size is compared against the declared total; a short file is retried instead of reported as success.
- **Oversized writes not intercepted** — written bytes exceeding the declared total deletes the file and raises an error.
- **v4.1.0 rejected repo/author inputs** — now supported.

**Unchanged (important)**

All mirror benchmarking and selection logic is inherited from v4.1.0 **unchanged**:

- 92 public mirrors + direct connection = 93 routes benchmarked concurrently
- Single round, stoppable at any moment to start downloading immediately
- Results written live, sorted by speed descending
- Background re-benchmark during download, switching above 1.30×
- Exponential backoff reconnect: 1.5 s / 3 s / 6 s / 12 s / 24 s, max 5 attempts
- Batch backup benchmarks once with the first repo and reuses the ordering

## 14. Release files

| File | Size | Purpose |
|---|---|---|
| `GitHub-Download-Accelerator-v4.3.2.exe` | 17.6 MB | Windows standalone binary (PyInstaller onefile) |
| `GitHub-Download-Accelerator-v4.3.2-linux-amd64.deb` | 92.4 MB | Linux package (Ubuntu / Debian amd64) |
| `github_downloader.py` | 82 KB | Single-file Python source, identical to the exe |
| `build_windows.bat` | — | Windows build script |
| `build_linux.sh` | — | Linux DEB build script |
| `build_macos.sh` | — | macOS DMG build script |
| `requirements.txt` | — | Python dependencies |
| `README.md` | — | This document (5 languages) |

## 15. License

MIT License. Free to use, modify, and redistribute with the copyright notice retained.
