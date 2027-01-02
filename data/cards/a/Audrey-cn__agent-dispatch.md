# Audrey-cn/agent-dispatch

⭐ 481 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**给编码 Agent 的本地模型网关：统一路由四协议并修复断流**

运行在 127.0.0.1 的本地 AI 模型网关与协议兼容层，面向使用编码 Agent 的开发者。统一入口支持 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议，在本地修复损坏的 tool call 与 SSE 流（剥离不兼容字段、放宽首字节/分块超时）、为纯文本模型经 Vision Reader 中转图片轮次，并在 429/503 时经授权切换备用，408/5xx 中断显示工具回执且拒绝盲重放。桌面端 + CLI 分发，请求逐跳记录延迟与 token。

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

- 本地网关统一 OpenAI Chat/Responses、Anthropic Messages、Gemini 四协议入口
- 在途修复 tool call schema 与 SSE 流，408/5xx 中断展示工具回执、禁止盲重放
- 文本模型经 opt-in Vision Relay 中转图片轮次
- Claude Code / Codex 一键接管绑定，字节级快照回滚

## 适用场景

- 让 Claude Code、Codex 等 CLI 走本地统一入口访问多个模型协议
- 上游拒绝工具 schema 或 SSE 卡顿时在本地修复而非中断会话
- 追踪每次请求的转发链路、修复动作、延迟与每日预算上限
- 需要在纯文本模型上处理图片轮次的 Agent 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local-first AI model gateway &amp; protocol compatibility layer for coding agents. Route OpenAI, Anthropic &amp; G
> L17: gateway:    127.0.0.1:18765 (Desktop Workbench + CLI · 100% local loopback)
> L53:     C["Coding Agents & Clients\nClaude Code · Codex · Cursor · Antigravity"] --> G["Dispatch Gateway · 127.0.0.1"]

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 14 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 517
    line [53, 99, 137, 158, 220, 276, 311, 371, 393, 464, 469, 470, 475, 475]
```

2026-12-18 53 → 2027-01-02 475（+422）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8d6c1168fc43` · [字段定义](../../DATASET.md)*
