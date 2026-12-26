# zouyee/dmlx

⭐ 64 · Zig · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 本地推理运行时：单二进制跑旗舰模型并接入编码 Agent**

面向 macOS Apple Silicon 的本地 LLM 推理运行时，以 7.9 MB 自包含 Zig 二进制提供 Metal + ANE + CPU 三引擎异构执行，无需 Python 或 libmlx。支持 6 条旗舰模型原生路径（Qwen、Gemma、Inkling、Muse-Glimmer、Qwen3-Omni、DeepSeek V4 Flash），内置无损投机解码、8 槽 PrefixCache、磁盘持久化快照与内存受限执行。提供 dmlx serve/pull/ask/connect 等 CLI，一条命令将 Claude Code、Codex、aider 等编码 Agent 配置到本地 OpenAI/Anthropic 兼容 API。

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

- 7.9 MB 自包含 Zig 二进制，零 Python/libmlx 依赖
- Metal + ANE + CPU SME 三引擎异构 offload
- 无损投机解码（T=0 与 T>0）与 8 槽 PrefixCache（TTFT 降低 19–43×）
- dmlx connect 一条命令接入 Claude Code/Codex/aider/Cline 等编码 Agent

## 适用场景

- 在 Apple Silicon Mac 上本地运行大模型服务编码 Agent
- 多轮 Agent 会话中降低首 token 延迟
- 在 48 GB 内存预算内运行 284B MoE 模型
- 本地全双工实时语音 + 视觉交互（Qwen3-Omni）

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Zero-MLX native Metal + ANE + CPU SME inference runtime for local AI agents on Apple Silicon.**
> L57: - **One-command harness wiring:** `dmlx connect --all --apply` configures **Claude Code**, **Codex** (`/v1/response

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-26"]
    y-axis "stars" 60 --> 65
    line [62, 61, 62, 63, 64]
```

2026-11-27 62 → 2026-12-26 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edcd5188197a` · [字段定义](../../DATASET.md)*
