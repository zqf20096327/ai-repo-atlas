# sesori-ai/sesori_apps_monorepo

⭐ 148 · Dart · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**用手机远程查看与控制本地 AI 编码代理的工具**

由手机应用（iOS/Android）、桌面端（macOS/Linux）与 Bridge CLI 三部分组成：Bridge 在本地与各编码代理对接，经 WebSocket 连到中继服务器，手机经同一中继配对；应用数据以 X25519 密钥交换加 XChaCha20-Poly1305 端到端加密，中继只转发加密帧。用户可在手机上浏览项目与会话、回答代理提问、批准步骤、停止或重启任务，并接收实时通知。Bridge 以 source-available 的 FSL-1.1-ALv2 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenCode、Codex CLI、Claude Code、Cursor、Copilot CLI 等 12 种编码代理接入
- X25519 + XChaCha20-Poly1305 端到端加密，中继仅路由加密帧
- 支持语音或键盘从手机回答代理、批准步骤、停止/重启任务
- 本地优先：代码、提示词与响应保留在本机

## 适用场景

- 离开电脑后继续跟进长时间运行的 AI 编码会话
- 在手机上批准代理的执行步骤或回答其提问
- 同时管理多个编码代理的项目与会话通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Sesori is the mobile cockpit for your AI coding sessions — Claude Code, OpenAI Codex CLI, Cursor, GitHub Copilot CL
> L54: The Bridge is a small source-available command-line tool that connects the app to your AI coding assistants — the f
> L92: A lightweight Bridge runs on your laptop alongside your AI coding assistant. It connects to a relay server over Web

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-23"]
    y-axis "stars" 142 --> 149
    line [143, 144, 145, 146, 147, 148, 148]
```

2026-11-24 143 → 2026-12-23 148（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a72cb5d5d8eb` · [字段定义](../../DATASET.md)*
