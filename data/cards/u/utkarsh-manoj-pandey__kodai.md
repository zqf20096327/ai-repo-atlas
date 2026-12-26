# utkarsh-manoj-pandey/kodai

⭐ 4 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/utkarsh-manoj-pandey/kodai) · 个人维护

**低内存、跨平台的自主编码 agent（规格阶段）**

用 Rust 编写的自主编码 agent 项目，当前处于规格/设计阶段：README 提供完整设计与构建计划，可由 AI 编码助手按里程碑逐个实现。目标特性包括：与本地 GGUF 模型（llama.cpp sidecar）及 OpenAI 兼容/Anthropic/Gemini 外部 API 协作；通过语法约束工具调用、结构化编辑、分层验证与升级机制让小模型可用；按 OS 沙箱、权限引擎、secret 令牌化、出口账本与审计日志保障安全；声明 RAM Governor、GPU failover、Resource Arbiter 等自有组件。尚未提供可执行产物，无安装包或发布版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型无关：本地 GGUF（llama.cpp sidecar）与外部 API（OpenAI 兼容/Anthropic/Gemini）
- 面向低 RAM 环境设计，支持 x86_64 + ARM64 的 Windows/macOS/Linux
- GPU 无关：NVIDIA/AMD/Intel/Apple 或任意 Vulkan 驱动，CPU 兜底
- 沙箱、权限引擎、审计日志与无遥测的安全设计

## 适用场景

- 在低内存硬件上运行本地模型的编码 agent
- 通过 AI 编码助手按规格文档逐里程碑构建该项目
- 希望对 agent 的权限与外发访问做审计的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **A low-RAM, model-agnostic, cross-platform autonomous coding agent.**
> L18: - Works with **local** GGUF models (managed llama.cpp sidecar) **and** external APIs (OpenAI-compatible, Anthropic,
> L10: **Status:** specification stage. The complete design and build plan live in `README/`.

## 星数曲线

```mermaid
xychart-beta
    title "utkarsh-manoj-pandey/kodai 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9bae403569a3` · [字段定义](../../DATASET.md)*
