# imbenrabi/Financial-Modeling-Prep-MCP-Server

⭐ 150 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) · 个人维护

**给 AI 助手接入 Financial Modeling Prep 财经数据的 MCP 服务器**

基于 Model Context Protocol 的服务器，将 Financial Modeling Prep API 封装为 267 个金融数据工具，覆盖股票、ETF、加密货币、外汇、大宗商品、财报、SEC 文件等 24 个工具集。支持三种运行模式：动态模式以 5 个元工具按需加载工具集、静态模式预载指定工具集、默认加载全部工具；通过内置的 toolception 实现运行时启停。提供托管实例与自托管两种部署方式，支持 npx 一行命令、npm 全局安装、Docker 源码构建，经 streamable HTTP 连接 Claude.ai/Claude Desktop 等客户端。需自行准备 FMP API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 267 个金融数据工具，分 24 个工具集
- 动态工具管理：5 个元工具按需启停工具集
- 托管实例可直接连接，无需本地安装
- npm/Docker/源码三种自托管方式

## 适用场景

- 让 Claude 等助手查询公司基本面与财报
- 在对话中获取股价、行情与新闻数据
- 自托管 MCP 服务器接入自定义 AI 客户端

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: A Model Context Protocol (MCP) server for the Financial Modeling Prep API, exposing 267 financial data tools to AI 
> L17: - **Three Server Modes** — Dynamic (5 meta-tools), Static (pre-loaded toolsets), or All Tools (default)
> L18: - **Flexible Deployment** — use the hosted instance or self-host via npm, Docker (built from source), or source

## 星数曲线

```mermaid
xychart-beta
    title "imbenrabi/Financial-Modeling-Prep-MCP-Server 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 148 --> 151
    line [149, 150, 150]
```

2026-12-04 149 → 2027-01-02 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `99515487d8a8` · [字段定义](../../DATASET.md)*
