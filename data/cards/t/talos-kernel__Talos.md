# talos-kernel/Talos

⭐ 15 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/talos-kernel/Talos) · [官网](https://talos-agent.ch) · 组织维护

**自托管终端/Telegram AI agent，用确定性权限内核约束执行**

面向 macOS/Linux（含 Raspberry Pi）的自托管 AI agent，可接入终端与 Telegram，执行搜索、写作和工具调用。核心机制是确定性权限内核：模型只提议动作，每个动作需绑定精确参数、一次有效 30 秒的能力令牌才能执行，外壳在 bubblewrap/sandbox-exec 沙箱运行，附只增审计轨迹与 277 个对抗测试场景。支持本地 Ollama、Claude Code CLI 或 API provider，另有 faster-whisper 本地语音转写。MIT 许可，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性权限内核：能力令牌绑定精确参数，一次有效 30 秒
- 沙箱化 shell 执行（bubblewrap/sandbox-exec）与 append-only 审计轨迹
- 277 个对抗性红队场景随每次变更运行
- 本地 faster-whisper 语音转写与 piper 离线语音合成

## 适用场景

- 让 AI agent 在终端安全执行搜索、笔记整理、报告生成等任务
- 通过 Telegram 远程审批和跟踪 agent 任务
- 在树莓派等自有硬件上运行本地模型的自主 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: Talos is an **open-source, self-hosted AI agent for terminal and Telegram** on macOS
> L33: tools — but only after a deterministic permission kernel has ruled on the action.

## 星数曲线

```mermaid
xychart-beta
    title "talos-kernel/Talos 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-12-01 16 → 2026-12-30 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `48dadddfb7ac` · [字段定义](../../DATASET.md)*
