# JerryLiu369/agent-web-search

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JerryLiu369/agent-web-search) · [官网](https://pypi.org/project/agent-web-search-mcp/) · 个人维护 · 中文 README

**给 AI agent 用的多后端网络搜索 CLI/MCP/插件工具**

将 19 个独立的 grounding（Responses、Messages、ARK、Gemini、Grok、DeepSeek 等）与搜索后端（Exa、Parallel、Brave、Tavily、Perplexity、DDGS 等）聚合到一个统一的 web_search 契约之后，通过 CLI、stdio/HTTP MCP、Python API 及 Hermes/DSH 插件形式供 agent 调用。默认提供 ddgs/exa/parallel 三个免 key 后端，其余通过环境变量配置 API key；输出为裁剪后的规范化 JSON（片段限 600 字符、并发执行、部分失败被忽略）。要求 Python 3.10+，MIT 许可。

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

- 19 个独立后端统一为一个 web_search 契约，通过环境变量选择启用集合
- 默认 ddgs/exa/parallel 三个后端免 API key 运行
- 支持 CLI+Skill、stdio/HTTP MCP、Python API、Hermes/DSH 插件五种接入方式
- 配置仅经环境变量读取，声明无遥测、凭据只从服务端环境变量读取

## 适用场景

- 给 Claude Code/Codex CLI 等 agent 添加 web_search 工具
- 部署远程 MCP 搜索服务（Bearer token 鉴权）
- 在 Python 项目中以统一接口调用多个搜索后端

## 场景标签

 · 领域:AI Agent 基础设施/搜索工具

## 证据(README 行号)

> L3:  Multi-provider web search CLI, MCP server, Python library, and native agent plugin.
> L74: Unlike traditional SERP metasearch wrappers that scrape Google/Bing/Baidu HTML with keyword fragments, Agent Web Se
> L182:  An open-source web search layer for AI agents exposing one `web_search` tool across CLI, MCP (stdio & Streamable 

## 星数曲线

```mermaid
xychart-beta
    title "JerryLiu369/agent-web-search 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [18, 17, 18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fe85c5edb187` · [字段定义](../../DATASET.md)*
