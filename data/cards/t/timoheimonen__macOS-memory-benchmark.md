# timoheimonen/macOS-memory-benchmark

⭐ 27 · C++ · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/timoheimonen/macOS-memory-benchmark) · 个人维护

**面向开发者的 Apple Silicon 内存带宽与延迟测量 CLI**

一款运行在 Apple Silicon Mac 上的底层命令行基准测试工具，使用 C++17 与 ARM64 汇编编写，测量 CPU 与 Metal GPU 内存带宽、缓存与主存延迟、访问模式性能、TLB 行为、核间 cache-line 交接延迟，以及合成的 LLM decode/prefill 内存流量（连续或分页 KV）。输出带校准与可重复性元数据的 JSON 结果，支持参数扫描与机器可读 stdout。通过 Homebrew 或源码 make 安装，需 macOS 26 与 Xcode 命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/带宽、指针追踪延迟、访问模式、TLB、核间交接等 7 种独立测量模式
- Metal GPU 带宽模式使用运行时编译的 compute kernel 与 GPU 时间戳
- 合成 LLM 内存画像：固定上下文 decode 与全提示 prefill，支持连续与分页 KV
- 固定随机种子、平衡重复循环、原子 JSON 检查点，结果可复现可审计

## 适用场景

- 在 Apple Silicon 上对比不同内存工作集与指针跨度的缓存延迟
- 评估 GPU 端 decode/prefill 内存访问模式的带宽表现
- 自动化脚本中用 JSON stdout 收集可复现的基准结果

## 场景标签

 · 领域:系统性能基准测试

## 证据(README 行号)

> L5: `memory_benchmark` is a low-level command-line tool for measuring CPU and Metal GPU memory bandwidth, synthetic LLM
> L25: - **Synthetic LLM memory profile:** CPU and capability-gated Metal measurements of fixed-context decode and full-pr
> L35: - macOS 26 or later on Apple Silicon (ARM64)

## 星数曲线

```mermaid
xychart-beta
    title "timoheimonen/macOS-memory-benchmark 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-20 23 → 2026-12-19 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1d26b89841cf` · [字段定义](../../DATASET.md)*
