# luqman-v1/9router-go

⭐ 358 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/luqman-v1/9router-go) · [官网](https://luqman-v1.github.io/9router-go/) · 个人维护

**Go 单二进制 LLM 网关：多供应商路由、故障转移与 token 节省**

自托管的 LLM 网关与路由器，以单个 Go 二进制运行（无需 Node.js），监听 OpenAI 兼容端点，在 OpenAI 与 Claude 格式间转换，并按订阅→低价→免费的次序做故障转移。提供 RTK 工具结果压缩（节省 20-40% token）、组合路由策略、多账号轮询、每 key 代理与预算限额、熔断器、SQLite WAL 持久化，内嵌 Svelte 仪表盘。支持 Docker、安装脚本与开机自启，可与上游 9Router 共享同一 SQLite 数据库。面向使用 CLI 编码工具并希望接入多家供应商的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制提供代理 API 与内嵌 Svelte 仪表盘，运行时无需 Node.js
- 订阅→低价→免费供应商自动故障转移与组合路由（fallback/round-robin/sticky/capacity/fusion）
- RTK Token Saver 压缩 tool_result 内容，声称节省 20-40% token
- 与上游 9Router（Next.js 版）直接共享同一 SQLite 数据库，无需迁移

## 适用场景

- 把 Claude Code、Cursor、Cline 等 CLI 工具统一接入 150+ 供应商与 1000+ 模型
- 订阅配额用尽时自动切换到低价或免费模型继续编码
- 为每个 API key 绑定代理池并做预算与速率上限管控
- 在无 Node.js 环境的服务器上以单二进制或 Docker 运行网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **9router-go is a self-hosted LLM gateway and AI router in one Go binary:** it listens on `http://localhost:20130/v
> L26: Same idea as 9Router, minus the Node.js runtime: **one Go binary** serves the proxy APIs + an embedded Svelte dashb
> L46: - ✅ **Single binary** — Go + embedded dashboard, works with Claude Code, Codex, Cursor, Cline, any CLI tool

## 星数曲线

```mermaid
xychart-beta
    title "luqman-v1/9router-go 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 312 --> 362
    line [316, 320, 325, 326, 327, 329, 332, 334, 337, 340, 341, 342, 343, 348, 347, 348, 349, 351, 354, 353, 354, 356, 357, 358, 358]
```

2026-12-02 316 → 2026-12-31 358（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `06949e2a04e7` · [字段定义](../../DATASET.md)*
