<p align="center">
  <img src="./assets/nterm.svg" width="88" alt="" />
</p>

<h1 align="center">nTerm</h1>

<p align="center">
  A fast, lightweight native terminal for Mac, inspired by iTerm2.<br />
  Free · Apple silicon · Chinese interface
</p>

<p align="center">
  <a href="https://nuonstudio.github.io/nterm/">Website</a> ·
  <a href="https://github.com/NuonStudio/nTerm/releases">Download</a> ·
  <a href="https://nuonstudio.github.io/nterm/#install">Installation guide</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

## Performance and app size

**Test environment:** Apple M2 · macOS 27.0.1 · zsh · htop 3.5.0

| Metric | nTerm 0.1.0 | iTerm2 3.7.11 | Reduction |
| :--- | ---: | ---: | ---: |
| Launch time | **235 ms** | 1,187 ms | 80% |
| App size | **2.80 MB** | 310.43 MB | 99% |
| Idle memory | **46.0 MiB** | 122.4 MiB | 62% |
| Idle CPU with the cursor hidden | **0.02%** | 0.53% | 96% |
| Idle CPU with the cursor blinking | **0.26%** | 4.47% | 94% |
| CPU while running `htop` | **0.18%** | 4.01% | 95% |
| CPU during fast log scrolling | **7.75%** | 30.05% | 74% |

Launch time runs from process start until the window is visible and zsh has produced output. We report median launch time, memory and CPU usage across three runs after warm-up. We calculated reductions from unrounded values using iTerm2 as the baseline. [Test methods and raw data](https://nuonstudio.github.io/nterm/#performance)
