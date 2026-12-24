# biocontext-ai/knowledgebase-mcp

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/biocontext-ai/knowledgebase-mcp) · [官网](https://biocontext.ai/registry/biocontext-ai/knowledgebase-mcp) · 组织维护

**面向生物医学 agentic AI 的 MCP 知识库服务器**

一个连接大语言模型系统与生物医学资源的 MCP 服务器，封装 14 个外部生物医学 API（如 EuropePMC、KEGG、STRING、AlphaFold DB），使 agentic LLM 能检索已验证信息并执行领域任务。通过 Model Context Protocol 提供统一接入层，可在本地以 uvx 或 Docker 部署，配合 Claude Desktop、IDE agent 或自建 agentic 系统使用；托管远程服务已停止，须本地运行。数据来源许可由用户自行合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 14 个生物医学 API 为 MCP 工具（文献、通路、蛋白互作等）
- 基于 FastMCP 可通过配置文件扩展 OpenAPI 服务
- 支持 Claude Desktop、VS Code/Cursor/WindSurf 等客户端配置
- 本地 uvx 或 Docker（gunicorn 多 worker）部署

## 适用场景

- 让 Claude Desktop 检索文献与通路数据库辅助科研
- 在自己的 agentic 系统中接入生物医学知识库工具
- 在 IDE 编码 agent 中查询基因、蛋白领域数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: **BioContextAI Knowledgebase MCP** is an MCP server implementation for common biomedical resources, enabling agenti
> L18: You run the Knowledgebase MCP on your own computer as an open-source package (see Installation). It works with Clau
> L24: BioContextAI Knowledgebase MCP exposes a number of external biomedical APIs. You can think of BioContextAI as a bro

## 星数曲线

```mermaid
xychart-beta
    title "biocontext-ai/knowledgebase-mcp 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-25 33 → 2026-12-24 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a04e609b3d25` · [字段定义](../../DATASET.md)*
