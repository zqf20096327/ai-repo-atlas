# mhajder/ghostfolio-mcp

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/mhajder/ghostfolio-mcp) · [官网](https://pypi.org/project/ghostfolio-mcp/) · 个人维护

**让 AI agent 读写 Ghostfolio 投资组合数据的 MCP 服务器**

基于 Python 的 Model Context Protocol 服务器，通过约 30 个工具暴露 Ghostfolio 的投资组合数据与操作：绩效与持仓查询、股息与现金流、账户与余额管理、交易增删改、基准对比、自选清单、行情与符号检索、汇率查询、交易导入导出等。安全机制包括只读模式、按标签禁用工具分类、速率限制、Bearer/OIDC/OAuth 认证，以及面向大型工具目录的 BM25/正则工具搜索。通过 PyPI、源码或 Docker 安装，需可访问的 Ghostfolio 实例与 API token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖账户、交易、持仓、股息、基准、自选清单、汇率、行情等约 30 个 MCP 工具
- 只读模式与按标签禁用工具分类控制写操作风险
- Bearer token 或 OIDC/OAuth 认证，支持速率限制与审计日志
- 可选 Sentry 监控与 FastMCP 工具搜索（bm25/regex）

## 适用场景

- 在 Claude 等 MCP 客户端中用自然语言查询和分析我的 Ghostfolio 投资组合
- 让 AI agent 帮我批量导入交易和更新持仓记录
- 以只读模式让 AI 生成组合绩效报告而不改动数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Let AI agents analyze and manage your Ghostfolio investment portfolio**
> L15: Ghostfolio MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programma
> L46: - Bearer token or OIDC/OAuth authentication for HTTP transports

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/ghostfolio-mcp 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-16", "2026-12-21"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-22 21 → 2026-12-21 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e9b00c2bc3c` · [字段定义](../../DATASET.md)*
