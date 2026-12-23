# JerryLiu369/agent-web-search

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JerryLiu369/agent-web-search) · [官网](https://pypi.org/project/agent-web-search-mcp/) · 个人维护 · 中文 README

**给 AI agent 提供统一 web_search 工具的多后端搜索聚合层**

为 AI agent 提供网页搜索能力的开源工具层：将 18 个独立后端（8 个模型原生 grounding + 10 个搜索/agent API）封装为统一的 web_search 契约，输出归一化最小 JSON（摘要限 600 字符、空字段省略、可选 answer）。接口形式覆盖 CLI、MCP（stdio 与 Streamable HTTP）、Python 库、Hermes/DSH 插件。默认 provider（ddgs/exa/parallel）无需 API key，凭据仅从服务端环境变量读取，声明无遥测；全部后端失败时返回 all_providers_failed。需 Python >=3.10，配置仅通过环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个独立后端接入统一 web_search 契约，输出归一化 JSON
- 默认 ddgs/exa/parallel 无需 API key 即可运行
- 支持 CLI+Skill、stdio/HTTP MCP、Python API、Hermes/DSH 插件五种集成方式
- 并发执行后端，部分失败被省略，全部失败才返回错误

## 适用场景

- 给 Claude Code/Codex CLI 等 agent 添加网页搜索工具
- 部署远程 MCP 服务器供 IDE 客户端调用
- 无需 API key 快速验证 agent 联网搜索能力

## 场景标签

`语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Multi-provider web search CLI, MCP server, Python library, and native agent plugin.
> L4:  18 independent model-native grounding &amp; search backends behind one unified <code>web_search</code> contract — z
> L181:  An open-source web search layer for AI agents exposing one `web_search` tool across CLI, MCP (stdio & Streamable 

## 星数曲线

```mermaid
xychart-beta
    title "JerryLiu369/agent-web-search 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [18, 17, 18, 19, 19]
```

2026-11-24 18 → 2026-12-23 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `caa6978ddb30` · [字段定义](../../DATASET.md)*
