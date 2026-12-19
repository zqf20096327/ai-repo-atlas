# Jubstaaa/hono-telescope

⭐ 28 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Jubstaaa/hono-telescope) · [官网](https://hono-telescope.ilkerbalcilar.com/telescope) · 个人维护

**Hono 应用的 Telescope 式调试面板，附带供 AI agent 读取遥测的 MCP 服务**

面向 Hono 框架应用的调试与可观测性工具，受 Laravel Telescope 启发：中间件记录每个请求内的日志、数据库查询、异常与出站 fetch 调用，在 /telescope 提供内置 React 仪表盘（Vite 构建内联进包内）。同一端点兼作 MCP 服务器，提供五个只读工具供编码 agent 读取运行中的遥测数据。零配置默认可用，支持 Node.js、Bun 与 Cloudflare Workers；生产环境默认禁用，启用需配置 basic auth。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仪表盘端点兼作 MCP 服务器，提供 5 个只读工具（recent_exceptions/recent_requests/request_detail/slow_queries/stats）
- 显式插桩 Prisma、Sequelize、MongoDB、Bun SQLite 的查询记录
- 存储为接口抽象，附契约测试套件供自定义适配器验证
- 生产环境默认禁用，启用时强制 dashboard.auth，敏感头与字段自动脱敏

## 适用场景

- 在开发环境查看每个请求的查询、异常与出站调用
- 让编码 agent 通过 MCP 直接读取运行中应用的报错与慢查询
- 为边缘运行时（Cloudflare Workers）上的 Hono 应用做请求级遥测

## 场景标签

 · 领域:Web 开发/调试与可观测性

## 证据(README 行号)

> L3: A debugging tool for Hono applications, inspired by Laravel Telescope: a dashboard of every request with the logs, q
> L11: - **MCP server**: the dashboard endpoint doubles as a Model Context Protocol server, so an AI agent can read live r

## 星数曲线

```mermaid
xychart-beta
    title "Jubstaaa/hono-telescope 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `921d665a5ab8` · [字段定义](../../DATASET.md)*
