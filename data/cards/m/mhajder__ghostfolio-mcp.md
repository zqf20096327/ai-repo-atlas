# mhajder/ghostfolio-mcp

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mhajder/ghostfolio-mcp) · [官网](https://pypi.org/project/ghostfolio-mcp/) · 个人维护

**面向 AI agent 的 Ghostfolio 投资组合 MCP 服务器**

基于 Python 的 Model Context Protocol 服务器，将开源财富管理工具 Ghostfolio 的数据与操作封装为可被 AI agent 调用的工具集：覆盖组合绩效、持仓、股息、账户余额、交易活动、基准对比、自选列表、市场数据、符号查找、汇率及交易导入导出等 40 余个工具。支持读写两种模式，提供只读模式、标签化工具过滤、速率限制、Bearer/OIDC/OAuth 认证、Sentry 可选监控及大工具集下的工具搜索变换。通过 PyPI 或源码安装，要求 Ghostfolio 实例 3.13.0 及以上。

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

- 40+ MCP 工具覆盖账户、交易、持仓、股息、基准、市场数据等操作
- 只读模式可禁用全部写操作，配合标签化工具过滤
- 支持速率限制、OIDC/OAuth 认证与 SSL/TLS
- 可选 Sentry 错误追踪与 FastMCP 工具搜索

## 适用场景

- 让 AI agent 查询和分析我的投资组合绩效与持仓
- 通过对话创建账户、记录交易或导入历史数据
- 在只读模式下让 AI 安全地监控资产状况

## 场景标签

 · 领域:金融/财富管理工具

## 证据(README 行号)

> L15: Ghostfolio MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programma
> L3: **Let AI agents analyze and manage your Ghostfolio investment portfolio**
> L46: - Bearer token or OIDC/OAuth authentication for HTTP transports

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/ghostfolio-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-16", "2026-12-25"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-26 21 → 2026-12-25 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dda202ee570e` · [字段定义](../../DATASET.md)*
