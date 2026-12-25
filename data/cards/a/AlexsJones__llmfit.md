# AlexsJones/llmfit

⭐ 41,916 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AlexsJones/llmfit) · 个人维护

**检测本地硬件并推荐可运行开源 LLM 的终端工具**

一个 Rust 编写的终端工具：自动检测 CPU、内存、GPU/VRAM 与加速器配置，对模型目录中的数百个模型按内存占用、速度、质量、上下文四个维度评分，给出量化格式下的适配建议。提供交互式 TUI、经典 CLI、Web 仪表盘与 REST API，支持多 GPU、MoE 架构、集群规划（读取 Kubernetes/Ray 配置）与社区基准分享；通过 winget/brew/pip/docker 等多渠道分发。工具本身不做推理，仅做选型与估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 100,158 位贡献者
- 涨星:近 1 天 **+48**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 376,246(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OLLAMA

## 能力要点

- 硬件自动检测：CPU/RAM/GPU/VRAM 与 CUDA、Apple Silicon、ROCm、OneAPI
- 模型兼容性引擎：按 GGUF/AWQ/GPTQ/EXL2 量化估算内存与 tok/s
- 集群模式：读取 Kubernetes/Ray/cluster.toml，规划 vLLM 可服务变体的 GPU 布局
- TUI、CLI、Web 仪表盘与 REST API 多种使用形态

## 适用场景

- 购买或配置 GPU 前评估哪些开源模型能在本地硬件上运行
- 为本地推理后端选择合适的量化格式与模型
- 在 GPU 集群上规划多个模型的副本与节点分配

## 场景标签

 · 领域:LLM 基础设施/模型选型

## 证据(README 行号)

> L17: Find out which open-source Large Language Models (LLMs) your hardware can comfortably run. `llmfit` inspects your C
> L40: Ships with an interactive TUI (default) and a classic CLI mode. Supports multi-GPU setups, MoE architectures, dynam

## 星数曲线

```mermaid
xychart-beta
    title "AlexsJones/llmfit 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 39052 --> 42176
    line [39312, 39381, 39439, 39462, 39496, 39515, 39533, 39575, 39603, 39620, 39640, 39662, 39715, 39746, 39772, 39922, 40318, 41012, 41189, 41458, 41536, 41642, 41724, 41794, 41834, 41872, 41916]
```

2026-11-26 39,312 → 2026-12-25 41,916（+2,604）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9228397abd37` · [字段定义](../../DATASET.md)*
