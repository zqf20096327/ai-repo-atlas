# mhajder/ghostfolio-mcp

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mhajder/ghostfolio-mcp) · [官网](https://pypi.org/project/ghostfolio-mcp/) · 个人维护

**面向 AI agent 的 Ghostfolio 投资组合 MCP 服务器**

基于 Python 的 Model Context Protocol 服务器，为开源财富管理工具 Ghostfolio 提供可编程访问接口。暴露 40 余个工具：账户管理、交易活动增删改、组合绩效与持仓查询、股息、基准对比、观察清单、汇率、行情数据、符号检索、资产档案及批量交易导入导出。支持只读模式限制全部写操作、按标签禁用工具类别、速率限制、Bearer/OIDC-OAuth 认证、可选 Sentry 监控，以及面向大工具集的 tool-search（bm25/regex）。前置要求 Ghostfolio 实例地址与 API token。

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

- 40+ MCP 工具覆盖组合查询、交易管理与数据导入导出
- 只读模式与按标签禁用工具类别的细粒度安全控制
- Bearer token 或 OIDC/OAuth 认证，支持速率限制
- FastMCP tool-search 缩减大工具目录的提示词体积

## 适用场景

- 让 AI 助手查询和分析我的 Ghostfolio 投资组合绩效
- 通过对话批量导入历史交易并管理账户
- 以只读模式安全地把组合数据接入自动化看板

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **Let AI agents analyze and manage your Ghostfolio investment portfolio**
> L15: Ghostfolio MCP Server is a Python-based Model Context Protocol (MCP) server designed to provide advanced, programma

## 星数曲线

```mermaid
xychart-beta
    title "mhajder/ghostfolio-mcp 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-16", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5803cff07d53` · [字段定义](../../DATASET.md)*
