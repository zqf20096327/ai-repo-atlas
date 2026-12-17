# Entelligence-AI/agentplay

⭐ 380 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Entelligence-AI/agentplay) · [官网](https://entelligence.ai/agentplay) · 组织维护

**把编码 agent 会话回放为地图与时间线的本地工具**

agentplay 读取本机上已有的编码 agent 会话记录（如 Claude Code 的 JSONL、Cursor 的 SQLite），为每个会话生成脱敏后的地图（radial tree，覆盖文件、工具、MCP 服务器、subagent、模型）与可播放的时间线，并在本地 127.0.0.1 启动查看器。无运行时依赖、无需账号与 API key，会话数据不离开本机；地图文档不包含提示词、回复文本、文件内容与命令参数，仅保留路径、工具名、token 数、错误类别等元数据，并提供三种路径脱敏模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 uvx 命令发现本机会话并构建脱敏回放，本地查看器无需账号或 API key
- 支持 10 种编码 agent 的会话解析（Claude Code、Codex、Cursor、Copilot、Kiro、Gemini CLI 等）
- 时间线支持 1x/4x/16x 播放、按键跳转到编辑/错误/重试，按任务/模型/subagent 重新定界
- 隐私设计：无遥测，地图不含提示词、文件内容与命令参数，路径可选 dirs_only/hashed 模式

## 适用场景

- 回放 Claude Code 会话，定位重试循环与失败命令
- 检查 agent 在编辑文件前读了哪些文件、漏掉了什么
- 查看会话中哪些 MCP 服务器失败、subagent 返回了什么
- 以脱敏地图形式向他人展示某个 agent 会话的过程

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: **See what your coding agent actually did. Replay every session as a map and a timeline: what it read, what it edit
> L116: ## Supported agents

## 星数曲线

```mermaid
xychart-beta
    title "Entelligence-AI/agentplay 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-17"]
    y-axis "stars" 369 --> 381
    line [370, 371, 372, 373, 375, 376, 380, 379, 380]
```

2026-11-18 370 → 2026-12-17 380（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cf1203f5d673` · [字段定义](../../DATASET.md)*
