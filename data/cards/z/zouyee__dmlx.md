# zouyee/dmlx

⭐ 68 · Zig · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 本地 LLM 推理运行时，面向 AI agent 工作负载**

dmlx 是一个运行在 Apple Silicon Mac 上的本地推理运行时，以单个 7.9 MB 的 Zig 原生二进制交付，不依赖 Python 运行时或 mlx-c/libmlx 链接。执行引擎组合 Metal GPU、Apple Neural Engine 与 CPU SME 三种异构卸载路径，支持无损投机解码（T=0/T=1）、2-4 槽连续批处理、8 槽 PrefixCache 前缀快照与磁盘持久化。提供 dmlx serve/pull/connect 等 CLI，可一键把 Claude Code、Codex、aider、Cline 等 agent harness 接到本地 OpenAI/Anthropic 兼容 API 上；模型存放于 ~/.cache/dmlx/models/。限制：仅面向 macOS Apple Silicon，6 条旗舰原生路径按特定型号与内存档位调优。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 7.9 MB 自包含 Zig 二进制，零 Python/libmlx 依赖
- Metal + ANE + CPU SME 三引擎异构卸载
- 无损投机解码（DFlash2/DSpine/MTP drafter）与 8 槽 PrefixCache
- dmlx connect 一条命令接入 7 种 coding-agent CLI，暴露 OpenAI/Anthropic 兼容 API

## 适用场景

- 在 Mac 上为本地 coding agent 提供低 TTFT 推理后端
- 在有限内存（≤24GB/48GB）的 Apple Silicon 上运行大参数模型
- 为 Claude Code/Codex 等工具配置本地推理服务
- 本地运行多模态/实时语音模型（Qwen3-Omni realtime）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Zero-MLX native Metal + ANE + CPU SME inference runtime for local AI agents on Apple Silicon.**
> L57: - **One-command harness wiring:** `dmlx connect --all --apply` configures **Claude Code**, **Codex** (`/v1/response

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 60 --> 69
    line [61, 62, 63, 64, 67, 68, 68]
```

2026-12-03 61 → 2027-01-01 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8635bb013a4e` · [字段定义](../../DATASET.md)*
