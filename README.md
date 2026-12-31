<p align="center">
  <img src="./assets/nterm.svg" width="88" alt="" />
</p>

<h1 align="center">nTerm</h1>

<p align="center">
  A fast, lightweight native terminal for Mac, inspired by iTerm2.<br />
  Free · Apple silicon · 11 interface languages
</p>

<p align="center">
  <a href="https://nuonstudio.github.io/nterm/">Website</a> ·
  <a href="https://github.com/NuonStudio/nTerm/releases">Download</a> ·
  <a href="https://nuonstudio.github.io/nterm/#install">Installation guide</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

## Performance and app size

Apple M2 · 16 GiB · macOS 27.0.1 · 3840 × 2160 px (2×) · 60 Hz · zsh · htop 3.5.0

| Metric | nTerm v0.1.0 | iTerm2 3.7.11 | Reduction |
| :--- | ---: | ---: | ---: |
| Warm start | **232 ms** | 1,184 ms | 80% |
| App size | **3.43 MB** | 310.43 MB | 99% |
| Installer size (DMG / ZIP) | **2.03 MB** | 85.86 MB | 98% |
| Idle memory with a blinking cursor | **70.6 MiB** | 113.4 MiB | 38% |
| Idle CPU with the cursor hidden | **0.016%** | 5.516% | 99.7% |
| Idle CPU with the cursor blinking | **0.29%** | 5.43% | 95% |
| CPU while running `htop` | **0.25%** | 7.16% | 96% |
| CPU during fast log scrolling | **11.55%** | 32.20% | 64% |
| Memory during fast log scrolling | **132.5 MiB** | 198.3 MiB | 33% |

We compared both apps on the same Mac. Startup and resource figures are medians of six runs per app after warm-up with a prerelease build of nTerm v0.1.0. Warm start ends when the window is visible and zsh has produced output. CPU use covers the terminal’s main process for 12 seconds. One core at full load is 100%. We remeasured file sizes and batch output with the release build.

### Batch output speed

| Output | nTerm v0.1.0 | iTerm2 3.7.11 | Change |
| :--- | ---: | ---: | ---: |
| UTF-8 Chinese logs | **34.34 MiB/s** | 3.79 MiB/s | +807.2% |
| ANSI color logs | **37.28 MiB/s** | 8.72 MiB/s | +327.6% |

We measured UTF-8 Chinese logs and ANSI color logs. Each sample contained 6 MiB in 65,536 lines. Timing began with the first write and ended when the terminal reported the correct final cursor position. Percentage changes use unrounded medians of six runs with iTerm2 as the baseline. [Test methods and measurements](https://nuonstudio.github.io/nterm/#performance)

---

<h3 align="center">
  <a href="https://nuonstudio.github.io/support/"><img src="./assets/support.svg" width="23" height="23" align="texttop" alt="" /> Support nTerm</a>
</h3>

<p align="center">If you find nTerm useful, you can buy us a coffee.</p>
