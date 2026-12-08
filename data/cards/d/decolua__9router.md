# decolua/9router

⭐ 33,256 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/decolua/9router) · [官网](https://9router.com) · 组织维护 · 中文 README

**面向 AI 编码工具的本地 LLM 路由网关与省 Token 工具**

本地运行的 AI 路由网关：将 Claude Code、Codex、Cursor、Cline 等 CLI 编码工具接入 40+ 提供商与 100+ 模型，暴露 OpenAI 兼容端点（localhost:20128/v1）。机制包括订阅→低价→免费的自动三级回退、每提供商多账号轮询、实时配额跟踪、OAuth 令牌自动刷新、OpenAI↔Claude↔Gemini 格式转换。RTK 在请求到达 LLM 前压缩 tool_result 内容，另有注入提示词以缩减输出token 的模式。通过 npm 全局安装，也支持源码/Docker 运行。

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

- 三级自动回退路由：Subscription → Cheap → Free
- RTK 在请求前压缩 git diff/ls/tree 等 tool_result 输出
- 格式转换覆盖 OpenAI ↔ Claude ↔ Gemini ↔ Cursor ↔ Kiro ↔ Vertex
- 自托管 STT/TTS/Embedding 提供商可按连接配置 baseUrl

## 适用场景

- 让 Claude Code 等编码工具接入免费或低价模型通道
- 多个订阅账号间轮询分摊请求避免触顶
- 压缩工具输出降低编码会话的 token 消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  **Connect All AI Code Tools (Claude Code, Cursor, Antigravity, Copilot, Codex, Gemini, OpenCode, Cline, OpenClaw...
> L35: - ✅ **Auto fallback** - Subscription → Cheap → Free, zero downtime
> L96: - OpenAI-compatible API: `http://localhost:20128/v1`

## 星数曲线

```mermaid
xychart-beta
    title "decolua/9router 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 32016 --> 33315
    line [32124, 32221, 32280, 32316, 32375, 32433, 32481, 32519, 32567, 32610, 32643, 32673, 32711, 32744, 32796, 32840, 32883, 32924, 32951, 32990, 33039, 33080, 33111, 33143, 33174, 33207, 33207]
```

2026-11-08 32,124 → 2026-12-08 33,207（+1,083）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `af7ba202fa07` · [字段定义](../../DATASET.md)*
