# decolua/9router

⭐ 33,822 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/decolua/9router) · [官网](https://9router.com) · 个人维护 · 中文 README

**把各 AI 编码 CLI 工具接入 40+ 免费或低价模型提供方的路由网关**

以本地服务形式运行的 AI 路由网关：为 Claude Code、Codex、Cursor、Cline 等编码 CLI 工具提供 OpenAI 兼容端点，接入 40+ 提供方与 100+ 模型；核心机制包括订阅→低价→免费的三级自动回退、多账号轮询、配额实时跟踪，以及 RTK 令牌压缩（对 tool_result 内容无损压缩以减少输入令牌）。提供 Dashboard 管理连接，支持格式转换（OpenAI↔Claude↔Gemini 等）、请求日志、用量统计与 Docker/VPS/Cloudflare Workers 部署。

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

- 三级自动回退路由（订阅→低价→免费）与多账号轮询
- RTK 令牌压缩：对 tool_result 自动检测并无损压缩
- OpenAI 兼容端点与多格式转换（OpenAI/Claude/Gemini/Cursor/Kiro/Vertex）
- 支持 Docker、VPS、Cloudflare Workers 等多种部署方式

## 适用场景

- 让 Claude Code/Cursor 等 CLI 工具走免费或低价模型通道
- 多账号与多提供方之间自动回退避免中途断流
- 压缩工具输出降低请求令牌消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  # 9Router - FREE AI Router & Token Saver
> L7:  **Connect All AI Code Tools (Claude Code, Cursor, Antigravity, Copilot, Codex, Gemini, OpenCode, Cline, OpenClaw...
> L35: - ✅ **Auto fallback** - Subscription → Cheap → Free, zero downtime

## 星数曲线

```mermaid
xychart-beta
    title "decolua/9router 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33006 --> 33896
    line [33080, 33111, 33143, 33174, 33207, 33256, 33316, 33359, 33372, 33405, 33425, 33455, 33474, 33513, 33540, 33562, 33580, 33603, 33623, 33640, 33656, 33675, 33698, 33722, 33755, 33786, 33822]
```

2026-12-03 33,080 → 2027-01-01 33,822（+742）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3297e3cb2423` · [字段定义](../../DATASET.md)*
