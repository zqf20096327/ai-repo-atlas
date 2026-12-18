# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**运行任意模型的编码 agent 原生桌面管理端**

Kuvo Code 是 macOS/Linux/Windows 上的 GPUI 原生桌面应用，作为编码 agent 的 harness：按项目组织会话、检视 Git 变更、提供文件/终端/浏览器侧边栏。以 bot 概念组织 AI 队友，各自有名字、任务、定时唤醒与群聊，可部署到自有服务器。opencode 作为其编码 agent 之一未经修改运行，Claude Code/Codex/Cursor 等也可并存接入；模型经订阅登录、API key 或免费模型使用。不接受外部代码贡献，许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意模型：订阅登录、API key 或免费模型，含 OpenRouter 的开放模型
- bot 具备记忆、定时唤醒与群聊，可自托管到自有服务器远程运行
- opencode 未修改接入，Claude Code/Codex/Cursor/Grok/Antigravity 并存运行
- agent 专用浏览器（Chrome for Testing）可读页、点击、输入、滚动

## 适用场景

- 在同一桌面按项目管理多个编码 agent 会话与变更
- 给每个 bot 指派固定任务（保构建绿、晨报）并定时自动运行
- 在自有服务器上持续运行 bot，本机关闭也不中断

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native harness for coding agents that works with any
> L84: - **Claude Code, Codex, Cursor, Grok and Antigravity** run beside opencode,

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-12-18"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-11-19 75 → 2026-12-18 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0fea98462019` · [字段定义](../../DATASET.md)*
