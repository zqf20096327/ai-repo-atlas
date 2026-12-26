# Ferhat-Yasinoglu/pusula

⭐ 28 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Ferhat-Yasinoglu/pusula) · [官网](https://pusula.fyajan.com) · 个人维护

**本地 AI 网关：一个端点路由数百个 AI 提供商并自动降级**

Pusula 是一个本地运行的 AI 网关（TypeScript/Node.js），将 375 个提供商目录化在同一个 `/v1` 端点之后，其中 157 个提供免费额度或无需密钥。请求按 16 个因子打分并从 20 种路由策略中选路，跨订阅/API 密钥/低价/免费四层自动降级；失败隔离到模型、连接或提供商三级熔断。内置 12 引擎的提示压缩管线与缓存，附本地仪表盘（AES-256-GCM 加密的 SQLite 存储），并作为带 110 个工具的 MCP 服务器与 A2A agent 暴露。安装方式覆盖 npx、npm 全局、Docker、Bun、源码、pnpm、Nix、Podman。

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

- 375 个提供商统一 `/v1` 端点，157 个免费额度或免密钥
- 20 种路由策略与 16 因子 `auto` 打分，四级提供商降级
- 三级失败隔离：提供商熔断、连接冷却、模型锁定
- MCP 服务器 110 个工具，支持 stdio/SSE/streamable HTTP 三种传输

## 适用场景

- 把 Claude Code、Codex CLI、Cursor 等工具的 base URL 指向本地网关统一管理
- 利用免费额度池降低 API 用量（附仪表盘实时额度页）
- 某个提供商宕机或限流时自动切换到备选路由
- 在本地仪表盘统一查看用量、成本与健康状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One endpoint for every AI provider, and a compass that picks the route.**
> L14: Keep Claude Code, Codex, Cursor and your other tools exactly as they are. Point their base URL at Pusula and every 
> L22: |375 providers|157 free tier or no key|20 routing strategies|16 factors|37 CLIs and agents|MCP server with 110 tool

## 星数曲线

```mermaid
xychart-beta
    title "Ferhat-Yasinoglu/pusula 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26"]
    y-axis "stars" 17 --> 29
    line [18, 21, 22, 27, 28, 28]
```

2026-12-14 18 → 2026-12-26 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `205c955b2064` · [字段定义](../../DATASET.md)*
