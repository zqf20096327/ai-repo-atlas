# Audrey-cn/agent-dispatch

⭐ 393 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**面向编码 Agent 的本地 AI 模型网关与协议兼容层**

运行于本机回环地址（127.0.0.1）的 AI 模型网关与协议兼容层，为编码 Agent 提供统一入口：支持 OpenAI Chat/Responses、Anthropic Messages、Google Gemini 四种协议，在请求转发中本地修复损坏的工具调用 schema 与 SSE 流，文本模型经 Vision Relay 处理图像轮次，客户端接管可字节级回滚。提供 Electron 桌面工作台与 CLI 两种形态，含请求检查器、故障转移追踪与每日预算上限；macOS 构建未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地入口路由 OpenAI/Responses/Anthropic/Gemini 四种协议
- 本地修复工具调用 schema 与畸形 SSE 流，输出后拒绝盲重放
- Vision Relay 使纯文本模型处理图像轮次，默认关闭需显式开启
- 一键接管 Claude Code/Codex 客户端配置并支持快照回滚

## 适用场景

- 为多个编码 Agent 统一管理本地模型路由与 API key
- 排查并修复 Provider 拒绝的工具调用与流式中断
- 追踪每次请求的跳数、修复记录与 token 消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local-first AI model gateway &amp; protocol compatibility layer for coding agents. Route OpenAI, Anthropic &amp; G
> L18: protocols:  OpenAI Chat · OpenAI Responses · Anthropic Messages · Google Gemini
> L53:     C["Coding Agents & Clients\nClaude Code · Codex · Cursor · Antigravity"] --> G["Dispatch Gateway · 127.0.0.1"]

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19 --> 427
    line [53, 99, 137, 158, 220, 276, 311, 371, 393]
```

2026-12-18 53 → 2026-12-26 393（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7fce59dba3a8` · [字段定义](../../DATASET.md)*
