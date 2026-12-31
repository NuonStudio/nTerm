<p align="center">
  <img src="./assets/nterm.svg" width="88" alt="" />
</p>

<h1 align="center">nTerm</h1>

<p align="center">
  对标 iTerm2 的轻量级 Mac 原生终端，启动快，资源占用低。<br />
  免费使用 · Apple 芯片 · 11 种界面语言
</p>

<p align="center">
  <a href="https://nuonstudio.github.io/nterm/?lang=zh">官网</a> ·
  <a href="https://github.com/NuonStudio/nTerm/releases">下载</a> ·
  <a href="https://nuonstudio.github.io/nterm/?lang=zh#install">安装说明</a> ·
  <a href="./README.md">English</a>
</p>

## 性能与体积对比

Apple M2 · 16 GiB · macOS 27.0.1 · 3840 × 2160 px (2×) · 60 Hz · zsh · htop 3.5.0

| 指标 | nTerm v0.1.0 | iTerm2 3.7.11 | 降幅 |
| :--- | ---: | ---: | ---: |
| 热启动耗时 | **232 ms** | 1,184 ms | 80% |
| 应用体积 | **3.43 MB** | 310.43 MB | 99% |
| 安装包体积（DMG / ZIP） | **2.03 MB** | 85.86 MB | 98% |
| 空闲内存占用（光标闪烁） | **70.6 MiB** | 113.4 MiB | 38% |
| 空闲时的 CPU 占用（光标隐藏） | **0.016%** | 5.516% | 99.7% |
| 空闲时的 CPU 占用（光标闪烁） | **0.29%** | 5.43% | 95% |
| 运行 `htop` 时的 CPU 占用 | **0.25%** | 7.16% | 96% |
| 快速滚动日志时的 CPU 占用 | **11.55%** | 32.20% | 64% |
| 快速滚动日志时的内存占用 | **132.5 MiB** | 198.3 MiB | 33% |

两款应用在同一台 Mac 上测试。启动和资源占用沿用 nTerm v0.1.0 预发布版的对比数据，各预热后取 6 轮中位数。热启动从进程启动算到窗口可见且 zsh 已有输出。CPU 只统计终端主进程，每轮 12 秒，单核满载计为 100%。体积和批量输出使用发布包复测。

### 批量输出速度

| 输出内容 | nTerm v0.1.0 | iTerm2 3.7.11 | 提升 |
| :--- | ---: | ---: | ---: |
| UTF-8 中文日志 | **34.34 MiB/s** | 3.79 MiB/s | +807.2% |
| ANSI 彩色日志 | **37.28 MiB/s** | 8.72 MiB/s | +327.6% |

这里展示 UTF-8 中文日志和 ANSI 彩色日志两项。每项 6 MiB，共 65,536 行。从首次写入计时，到终端返回正确的最终光标位置为止。数值越高，输出越快。提速幅度以 iTerm2 为基准，用未取整的 6 轮中位数计算。[测试方法与实测数据](https://nuonstudio.github.io/nterm/?lang=zh#performance)

---

<h3 align="center">
  <a href="https://nuonstudio.github.io/support/?lang=zh"><img src="./assets/support.svg" width="23" height="23" align="texttop" alt="" /> 支持 nTerm</a>
</h3>

<p align="center">如果 nTerm 对你有帮助，欢迎请我们喝杯咖啡。</p>
