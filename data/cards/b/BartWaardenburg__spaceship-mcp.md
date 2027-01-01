# BartWaardenburg/spaceship-mcp

⭐ 14 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/BartWaardenburg/spaceship-mcp) · [官网](https://www.npmjs.com/package/spaceship-mcp) · 个人维护

**经 MCP 客户端以自然语言管理 Spaceship 域名/DNS 的服务器**

社区维护的非官方 Model Context Protocol 服务器，封装 Spaceship API：提供 48 个工具（8 类），覆盖域名注册/续费/转移/恢复、13 种 DNS 记录的类型安全创建、联系人管理与 SellerHub 域名市场挂牌，并通过 MCP Resources/Prompts 提供被动上下文与引导式工作流。需 Spaceship API key/secret 作为环境变量，通过 npx 或 Docker 运行，兼容任何支持 MCP 的客户端（Claude Desktop、Cursor、Windsurf、Cline、Zed 等）。附 Zod 输入校验、缓存、限流重试与 453 个单元测试。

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

- 48 个工具覆盖 Spaceship API 全部功能域，含 13 种 DNS 记录类型的专用创建工具
- DNS 对齐分析：比对预期与实际记录以发现配置错误
- 5 个 MCP Resources、9 个 MCP Prompts、资源订阅与缓存/限流机制
- Docker 镜像与 npx 两种运行方式，工具集可按类别过滤

## 适用场景

- 在 Claude Desktop / Cursor 等客户端用自然语言管理域名与 DNS 记录
- 批量检查并修正域名 DNS 配置错误
- 通过 SellerHub 上架域名出售并生成结账链接

## 场景标签

 · 领域:域名/网络管理

## 证据(README 行号)

> L10: A community-built Model Context Protocol (MCP) server for the Spaceship API. Manage domains, DNS records, contacts,
> L201: - **48 tools** across 8 categories covering the full Spaceship API

## 星数曲线

```mermaid
xychart-beta
    title "BartWaardenburg/spaceship-mcp 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0b5b2294d5a2` · [字段定义](../../DATASET.md)*
