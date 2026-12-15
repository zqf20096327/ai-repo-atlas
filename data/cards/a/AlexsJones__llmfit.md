# AlexsJones/llmfit

⭐ 40,318 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AlexsJones/llmfit) · 个人维护

**本地 LLM 用户：一条命令找出硬件能跑哪些模型**

llmfit 是检测本地硬件并推荐可运行开源 LLM 的终端工具：读取 CPU、内存、GPU/VRAM 配置，对模型目录按内存占用、速度、质量、上下文四个维度打分，覆盖 GGUF/AWQ/GPTQ/EXL2 量化格式。提供交互式 TUI、CLI、Web 仪表盘与 REST API；支持多 GPU、MoE 架构、Kubernetes/Ray 集群模式，以及 Ollama、llama.cpp、MLX、LM Studio 等本地运行时的配合使用。用 Rust 编写，通过 WinGet/Scoop/Homebrew/cargo/Docker 等多渠道分发。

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

- 硬件自动检测：CPU/内存/GPU/VRAM 与 CUDA、Apple Silicon、ROCm、OneAPI
- 模型兼容性引擎：按量化格式估算内存占用与 token/s
- 集群模式：对 Kubernetes/Ray 集群排序 vLLM 可服务变体
- TUI、Web 仪表盘与 REST API 多种交互方式

## 适用场景

- 购买或配置本地推理硬件前，先查哪些模型能跑
- 在多 GPU 服务器上规划 vLLM 部署的切分方式
- 向自动化流水线输出硬件遥测与推荐 JSON

## 场景标签

 · 领域:LLM 基础设施/模型选型

## 证据(README 行号)

> L17: Find out which open-source Large Language Models (LLMs) your hardware can comfortably run. `llmfit` inspects your C
> L34: - **REST API Endpoint**: Exposes standard HTTP JSON endpoints (`/api/v1/system`, `/api/v1/models`) for integration 
> L40: Ships with an interactive TUI (default) and a classic CLI mode. Supports multi-GPU setups, MoE architectures, dynam

## 星数曲线

```mermaid
xychart-beta
    title "AlexsJones/llmfit 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 38896 --> 40447
    line [39025, 39049, 39084, 39112, 39148, 39197, 39241, 39270, 39312, 39381, 39439, 39462, 39496, 39515, 39533, 39575, 39603, 39620, 39640, 39662, 39715, 39746, 39772, 39922, 40318]
```

2026-11-16 39,025 → 2026-12-15 40,318（+1,293）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c14fcb01da4a` · [字段定义](../../DATASET.md)*
