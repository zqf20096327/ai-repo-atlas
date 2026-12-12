# fajarhide/contexere

⭐ 383 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/fajarhide/contexere) · [官网](https://omni.weekndlabs.com/docs) · 个人维护

**为多个 AI 编码 agent 提供统一上下文压缩与密钥脱敏的 CLI**

Contexere（前身为 OMNI）以 CLI 形式在 Claude Code、Codex、Cursor、Gemini CLI 等编码 agent 与模型之间插入一层钩子：重写工具输出，剔除进度噪声、折叠 agent 已读过的文件为单行句柄、将凭据替换为 [REDACTED] 后再交给模型；被移除内容保留在本地可恢复。提供 doctor（检查钩子与 MCP 服务器连通）、stats（统计节省）、scan（按指纹列出已泄露密钥）等命令。按 host 分为 Full / Handoff-first / MCP-only 三档支持级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具输出重写：折叠已读文件、保留结果与失败、去除进度噪声
- 凭据自动替换为 [REDACTED]，密钥不进入模型输入
- contexere scan 按指纹列出 agent 已发送的密钥
- 支持 18 个 agent，按 Full/Handoff-first/MCP-only 三档接入

## 适用场景

- 降低编码 agent 的 token 消耗与账单开销
- 防止构建/测试输出中的密码或 token 进入模型上下文
- 在多台机器与多个 agent 间保持一致的 agent 工作流（规划中）

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L5:  Your AI agent, the same in every environment: its workflow, tools and access come with it, and its keys never reach
> L75: |**Full** (rewrites tool output before the model reads it)|Claude Code, Codex CLI, Gemini CLI, OpenClaw, Hermes, Pi
> L77: |**MCP-only** (memory and recall, plus `contexere_run`)|Cline, Roo, OpenCode, VS Code, Zed, Copilot, Antigravity|

## 星数曲线

```mermaid
xychart-beta
    title "fajarhide/contexere 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 376 --> 384
    line [377, 378, 379, 380, 381, 380, 381, 382, 383]
```

2026-11-13 377 → 2026-12-12 383（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1c6167f6ea80` · [字段定义](../../DATASET.md)*
