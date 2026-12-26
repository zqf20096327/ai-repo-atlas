# bestspear/Zero

⭐ 5 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bestspear/Zero) · 个人维护 · 中文 README

**面向终端用户的桌面自主 AI Agent 工作区，长上下文持久运行**

基于 Electron + React + TypeScript 构建的桌面 AI Agent 工作区，核心是尾锚定不压缩上下文架构：不可变前缀加每次迭代在尾部临时锚定 5+1 个核心模块，宣称长会话中 KV 缓存命中率约 99%，支持最高 1M token 上下文。提供计划完成门控、子代理编排、原生 MCP（HTTP/SSE/Stdio）、三层渐进式技能、快照崩溃恢复，以及内置共享会话浏览器（WebView 与 Headless Chromium 共用 Cookie）。需 Node.js ≥20 与 npm ≥10，从源码安装运行，需自行配置模型 Provider 与 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 尾锚定固定上下文与约 99% KV 缓存复用，上下文窗口最高 1M token
- 原生 MCP 支持（Streamable HTTP / HTTP+SSE / Stdio）
- 范围化子代理编排与实时 Inspector
- 内置 WebView 与 Headless Chromium 共享会话的浏览器自动化

## 适用场景

- 让 Agent 长时间自主执行多步骤任务并在完成后自动继续
- 登录一次浏览器后让 Agent 无头自动化网页操作
- 通过自然语言创建可复用的三层渐进式技能
- 接入本地 Ollama 或云端 API 长会话对话

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An Autonomous Desktop AI Agent Workspace**
> L15: **Zero** is a calm, production-grade desktop AI Agent workspace built with Electron, React, and TypeScript. Designe

## 星数曲线

```mermaid
xychart-beta
    title "bestspear/Zero 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-20 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b6cdc530e61c` · [字段定义](../../DATASET.md)*
