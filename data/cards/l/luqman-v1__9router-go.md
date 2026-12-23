# luqman-v1/9router-go

⭐ 354 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/luqman-v1/9router-go) · [官网](https://luqman-v1.github.io/9router-go/) · 个人维护

**给 CLI 编码工具用的 Go 单二进制 LLM 路由网关**

以单个 Go 二进制提供 LLM 代理网关与内嵌 Svelte 面板：将 Claude Code、Cursor、Codex 等工具接入 150+ 提供商、1000+ 模型，运行时无需 Node.js。机制包括 RTK 工具输出压缩、订阅→低价→免费的自动回退、combo 路由策略（fallback/round-robin/sticky/fusion）、多账号轮换、按密钥代理池、熔断与用量/预算控制。数据持久化为 SQLite WAL，与上游 9Router（Next.js 版）共享同一数据库，提供后台守护、开机自启、doctor 诊断等运维命令。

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

- 单 Go 二进制含代理与内嵌面板，CGO-free，无需 Node.js 运行时
- RTK 自动压缩 tool_result 内容，宣称节省 20-40% token
- 多级自动回退与 combo 路由（fallback/round-robin/sticky/capacity/fusion）
- 与上游 9Router 直接共享同一 SQLite 数据库，无需迁移

## 适用场景

- 为 Claude Code / Cursor 等 CLI 工具配置统一的本地 LLM 接入端点
- 订阅配额受限时自动回退到免费或低价模型继续编码
- 管理多提供商、多账号的密钥池并追踪用量与预算

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: Same idea as 9Router, minus the Node.js runtime: **one Go binary** serves the proxy APIs + an embedded Svelte dashb
> L9: **Connect Claude Code, Cursor, Antigravity, Codex, Gemini, OpenCode, Cline, OpenClaw... to 150+ AI providers & 1000+

## 星数曲线

```mermaid
xychart-beta
    title "luqman-v1/9router-go 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 299 --> 359
    line [304, 306, 307, 309, 308, 309, 316, 320, 325, 326, 327, 329, 332, 334, 337, 340, 341, 342, 343, 348, 347, 348, 349, 351, 354]
```

2026-11-24 304 → 2026-12-23 354（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ebd53061f909` · [字段定义](../../DATASET.md)*
