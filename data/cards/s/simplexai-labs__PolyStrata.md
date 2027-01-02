# simplexai-labs/PolyStrata

⭐ 3,372 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护

**本地 PC 运行大模型的推理引擎与 API 服务器**

PolyStrata 在普通 PC 上运行大型开源模型，提供模型引擎（strata-poly 与基于 Strata 的引擎）、本地 API 服务器与 CLI，在 localhost 暴露 OpenAI/Anthropic 格式 API。支持 MoE 与稠密模型的 GGUF 量化权重，数据不出本机。提供 Windows/Linux/macOS 一键安装脚本与 Docker 镜像、硬件自动调优（benchmark 并保存 profile）、一条命令以隔离环境启动 Claude Code/Codex/OpenCode 等编码 agent，并配套桌面聊天应用 Linger。不同模型对显存/RAM/平台有明确要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 OpenAI/Anthropic API 服务器，可在运行中切换已安装模型
- 一条命令启动 Claude Code/Codex/OpenCode 且不改全局配置
- 硬件自动调优：基准测试、T=0 验证并按硬件指纹保存 profile
- 覆盖 CUDA/HIP/Metal 与 Docker 镜像（cuda13/cuda12/ROCm）

## 适用场景

- 在自己的电脑上本地运行并对话/写代码，不依赖云端
- 让本地模型作为 Claude Code 等编码 agent 的后端
- 在游戏本等受限硬件上按显存/内存选型并自动调优参数

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: |**PolyStrata**|Local MoE & dense model engine, API server, and CLI|Latest Releases (macOS / Linux / Windows)|
> L83: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L111: - **Qwen3.8-Flash-Next** on an NVIDIA or AMD graphics card with

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1747 --> 3519
    line [1894, 1977, 2065, 2134, 2262, 2405, 2455, 2520, 2583, 2635, 2706, 2743, 2808, 2874, 2924, 2977, 3024, 3060, 3088, 3129, 3159, 3202, 3237, 3306, 3341, 3372, 3372]
```

2026-12-04 1,894 → 2027-01-02 3,372（+1,478）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `56e2f55a9d85` · [字段定义](../../DATASET.md)*
