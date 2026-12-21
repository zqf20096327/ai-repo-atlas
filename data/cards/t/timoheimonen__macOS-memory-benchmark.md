# timoheimonen/macOS-memory-benchmark

⭐ 27 · C++ · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/timoheimonen/macOS-memory-benchmark) · 个人维护

**Apple Silicon 内存带宽/延迟微基准 CLI（含合成 LLM 内存负载）**

面向 Apple Silicon Mac 的底层命令行微基准工具，测量 CPU 与 Metal GPU 内存带宽、缓存与主存延迟、访问模式、TLB 行为、双核缓存行交接协议延迟，以及以固定上下文 decode/full-prompt prefill 形式模拟的 LLM 内存流量。CPU 路径用 ARM64 汇编，GPU/LLM 模式用运行时编译的 Metal 内核；运行输出校准、负载、可复现性元数据与机器可读 JSON。面向做受控微架构研究的用户；LLM 部分为合成内存负载而非真实推理。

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

- 七种主模式：CPU 带宽/延迟、访问模式、TLB、核间交接、GPU 带宽、合成 LLM 内存
- 合成 LLM decode/prefill 内存画像，支持 contiguous 与 paged KV 布局
- 显式种子、重复循环、笛卡尔参数扫描与原子 JSON 检查点保证可复现
- 结果输出机器可读 JSON（stdout）供审计与比较

## 适用场景

- 对 Apple Silicon 的缓存/内存层次做受控微架构实验
- 测量 LLM decode/prefill 场景下的内存访问流量特征
- 以 JSON 输出和固定种子做可复现的参数扫描基线

## 场景标签

 · 领域:系统/性能测量工具

## 证据(README 行号)

> L5: `memory_benchmark` is a low-level command-line tool for measuring CPU and Metal GPU memory bandwidth, synthetic LLM
> L25: - **Synthetic LLM memory profile:** CPU and capability-gated Metal measurements of fixed-context decode and full-pr

## 星数曲线

```mermaid
xychart-beta
    title "timoheimonen/macOS-memory-benchmark 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-22 23 → 2026-12-21 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `7009feca8ed5` · [字段定义](../../DATASET.md)*
