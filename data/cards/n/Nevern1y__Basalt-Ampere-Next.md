# Nevern1y/Basalt-Ampere-Next

⭐ 44 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Nevern1y/Basalt-Ampere-Next) · 个人维护

**在消费级 GPU 上本地运行大语言模型的推理引擎（Basalt 独立分支）**

面向 Windows 与 Linux x64 的本地大模型推理引擎，为 Basalt 独立分支。内置 10 个 CUDA 原生模型适配器，并可通过可选运行时加载 GGUF 与 Safetensors 格式。关键机制：MoE 专家在 VRAM 与系统内存间分层放置、统一显存预算管理、v3 zero-copy sidecar 混合量化、提示前缀与会话状态复用，用于权重超出显存时的本地对话与编码。以 ZIP 包分发，Python 3.12 运行，模型权重不含在内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个原生 CUDA 适配器，支持 Vision、MTP/DFlash2 投机采样等能力
- MoE 专家 CPU/GPU 分层放置，支持权重超出显存的本地运行
- 提示前缀与会话状态复用，对话分支无需整体重算
- 共享仪表盘与 OpenAI 兼容 API（127.0.0.1:19940/v1）

## 适用场景

- 在 10GB 显存的 RTX 3080 等消费级显卡上运行 30B 级 MoE 模型
- 本地对话与编程 Agent 场景的模型推理
- 加载已有的 .basalt / GGUF / Safetensors 模型文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Basalt Ampere Next is an independent fork of Basalt. We work inside the inference engine, from the CUDA kernels tha
> L109: Point your OpenAI-compatible client at `http://127.0.0.1:19940/v1` and select `local`. The first request loads the
> L113: The dashboard and API are shared. Only `.basalt` packs use the native engine. For other formats, install the match

## 星数曲线

```mermaid
xychart-beta
    title "Nevern1y/Basalt-Ampere-Next 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 43
    line [8, 15, 20, 22, 26, 34, 36, 40, 40]
```

2026-12-24 8 → 2027-01-02 40（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e89b49e32d34` · [字段定义](../../DATASET.md)*
