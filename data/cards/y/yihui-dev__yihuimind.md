# yihui-dev/yihuimind

⭐ 3 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yihui-dev/yihuimind) · 个人维护 · 中文 README

**Agent 原生的个人项目工作台：知识库+看板+22个MCP工具**

本地优先的 Next.js 个人工作台，将 Markdown 知识库、周主线看板、个人时间线、每日拍板箱与指标看板整合为一，并内置 22 个原生 MCP 工具供 Claude Code、Codex CLI、Cursor 等 Agent 通过 stdio 或 Streamable HTTP 接入。所有 Agent 写入强制乐观锁、幂等键、SAVEPOINT 干跑预览与审计日志。默认内嵌 PGlite（PostgreSQL WASM）零 Docker 零 .env 运行，可切换 Docker Compose PostgreSQL 或自托管云端部署；支持 Cloudflare R2 / S3 大素材存储与 X 收藏同步浏览器插件。当前主语言为简体中文，英文界面为 Beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个原生 MCP 工具，写入强制乐观锁/幂等键/干跑预览/审计日志
- 内置 PGlite（PostgreSQL WASM），pnpm install && pnpm dev 即可运行，无需 Docker
- pnpm mcp:print-config 一键打印 Claude Code / Cursor / Codex CLI 接入配置
- 多格式知识库：Markdown/MDX、ECharts、Excalidraw、CSV 与倍速朗读

## 适用场景

- 同时用多个 AI Agent 推进个人项目时统一管理任务与文档
- 把散落在终端会话里的主线进度、待拍板草稿汇总成一个驾驶舱
- 在本地安全护栏内让 Agent 直接读写自己的 Markdown 知识库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **把 Markdown 知识库、周主线看板、个人时间线、每日拍板箱、指标看板与 22 个原生 MCP 工具合为一体。**
> L30: - **原生 MCP + 生产级写保护**：内置 22 个 MCP 工具，所有写入强制校验**乐观锁（`expectedVersion`）**、**幂等键（`idempotencyKey`）**、**`SAVEPOINT` 干跑预
> L114: ## 接入你的 AI Agent（22 个原生 MCP 工具）

## 星数曲线

```mermaid
xychart-beta
    title "yihui-dev/yihuimind 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cb6efb3ced48` · [字段定义](../../DATASET.md)*
