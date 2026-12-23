# imbenrabi/Financial-Modeling-Prep-MCP-Server

⭐ 150 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) · 个人维护

**面向 AI 助手的 Financial Modeling Prep 数据 MCP 服务器**

将 Financial Modeling Prep API 封装为 MCP 服务器，向 AI 助手暴露 267 个金融数据工具，覆盖股票、ETF、加密货币、外汇、大宗商品、宏观经济、SEC 文件、内部人与机构交易等 24 个工具集。提供三种运行模式：Dynamic（5 个元工具按需加载工具集）、Static（预加载指定工具集）与 All Tools（默认加载全部工具）；支持托管实例、npx、npm 全局安装、Docker 源码构建与源码部署，通过 Streamable HTTP 与 Claude.ai、Claude Desktop 及自定义客户端连接。使用需自备 FMP API key；Docker 无预构建镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 267 个金融数据工具，分 24 个工具集
- 基于 toolception 的动态工具管理，支持运行时启停工具集
- 提供托管实例与 npm/Docker/源码多种部署方式
- Streamable HTTP 传输，兼容 Claude.ai 与 Claude Desktop

## 适用场景

- 让支持 MCP 的 AI 助手查询股价、财报与公司基本面
- AI 辅助分析 ETF、外汇、加密货币与宏观数据
- 检索 SEC 文件、新闻与内部人/机构交易记录
- 自托管网关为多个客户端统一提供金融数据工具

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: A Model Context Protocol (MCP) server for the Financial Modeling Prep API, exposing 267 financial data tools to AI 
> L17: - **Three Server Modes** — Dynamic (5 meta-tools), Static (pre-loaded toolsets), or All Tools (default)
> L80: - **Claude.ai / Claude Desktop** — add as a remote connector (Settings > Connectors)

## 星数曲线

```mermaid
xychart-beta
    title "imbenrabi/Financial-Modeling-Prep-MCP-Server 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-14", "2026-12-23"]
    y-axis "stars" 148 --> 151
    line [149, 150, 150]
```

2026-11-24 149 → 2026-12-23 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a76789757dfe` · [字段定义](../../DATASET.md)*
