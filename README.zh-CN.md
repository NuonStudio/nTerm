<p align="center">
  <img src="./assets/nterm.svg" width="88" alt="" />
</p>

<h1 align="center">nTerm</h1>

<p align="center">
  对标 iTerm2 的轻量级 Mac 原生终端，启动快，资源占用低。<br />
  免费使用 · Apple 芯片 · 中文界面
</p>

<p align="center">
  <a href="https://nuonstudio.github.io/nterm/?lang=zh">官网</a> ·
  <a href="https://github.com/NuonStudio/nTerm/releases">下载</a> ·
  <a href="https://nuonstudio.github.io/nterm/?lang=zh#install">安装说明</a> ·
  <a href="./README.md">English</a>
</p>

## 性能与体积对比

**测试环境：** Apple M2 · macOS 27.0.1 · zsh · htop 3.5.0

| 指标 | nTerm 0.1.0 | iTerm2 3.7.11 | 降幅 |
| :--- | ---: | ---: | ---: |
| 启动耗时 | **235 ms** | 1,187 ms | 80% |
| 应用体积 | **2.80 MB** | 310.43 MB | 99% |
| 空闲内存占用 | **46.0 MiB** | 122.4 MiB | 62% |
| 空闲时的 CPU 占用（光标隐藏） | **0.02%** | 0.53% | 96% |
| 空闲时的 CPU 占用（光标闪烁） | **0.26%** | 4.47% | 94% |
| 运行 `htop` 时的 CPU 占用 | **0.18%** | 4.01% | 95% |
| 快速滚动日志时的 CPU 占用 | **7.75%** | 30.05% | 74% |

启动耗时从启动应用算到窗口可见且 zsh 已有输出。耗时、内存和 CPU 占用均取预热后 3 轮的中位数。降幅以 iTerm2 为基准，按未取整的数据计算。[测试方法与原始数据](https://nuonstudio.github.io/nterm/?lang=zh#performance)
