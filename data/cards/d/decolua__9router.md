# decolua/9router

⭐ 33,623 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/decolua/9router) · [官网](https://9router.com) · 组织维护

**AI 编程 CLI 的路由网关：接入 40+ 提供商并自动降级省 token**

本地运行的 AI 模型路由网关，以 npm 全局安装后提供 Dashboard 与 OpenAI 兼容端点（http://localhost:20128/v1），供 Claude Code、Codex、Cursor、Cline 等 CLI 工具接入。机制包括：订阅→廉价→免费模型的三层自动降级路由、每提供商多账号轮询、实时配额追踪、OpenAI/Claude/Gemini/Cursor 等格式互译；RTK 在请求送达模型前自动压缩 tool_result 内容以节省输入 token，并支持压缩输出风格的提示注入模式。注意：Kiro 免费层已改为每月 50 credits 上限，OpenCode Free 模型列表随时间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.8 天,年发版 73,333 位贡献者
- 涨星:近 1 天 **+66**(自 20261016 起算)
- 安装:npm 包 `9router` 月下载 234,070
- 平台:— · 协议:OPENAI-API / OLLAMA

## 能力要点

- 订阅→廉价→免费三层自动降级路由，多账号轮询
- RTK 在请求前压缩 tool_result（git diff/ls/tree 等 8 种过滤器，失败自动保留原文）
- OpenAI↔Claude↔Gemini↔Cursor↔Kiro↔Vertex 格式互译
- 自托管 STT/TTS/Embedding 提供商支持自定义 baseUrl 且无云端回退

## 适用场景

- 让 Claude Code/Cursor 等编程 CLI 在配额用尽时自动切换到免费模型继续工作
- 管理同一提供商的多个账号做轮询分摊
- 追踪各订阅配额并在重置前用满额度
- 接入本地 whisper.cpp/vLLM 提供语音与嵌入服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  # 9Router - FREE AI Router & Token Saver
> L7:  **Connect All AI Code Tools (Claude Code, Cursor, Antigravity, Copilot, Codex, Gemini, OpenCode, Cline, OpenClaw...
> L67:   Endpoint: http://localhost:20128/v1

## 星数曲线

```mermaid
xychart-beta
    title "decolua/9router 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 32657 --> 33710
    line [32744, 32796, 32840, 32883, 32924, 32951, 32990, 33039, 33080, 33111, 33143, 33174, 33207, 33256, 33316, 33359, 33372, 33405, 33425, 33455, 33474, 33513, 33540, 33562, 33580, 33603, 33623]
```

2026-11-24 32,744 → 2026-12-23 33,623（+879）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1bf3eb7f1f0a` · [字段定义](../../DATASET.md)*
