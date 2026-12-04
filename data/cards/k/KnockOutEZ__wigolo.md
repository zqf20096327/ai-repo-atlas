# KnockOutEZ/wigolo

⭐ 5,576 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**为 AI agent 提供本地化网络搜索、抓取与研究能力的 MCP 服务器**

wigolo 将搜索、抓取、爬取、结构化抽取、缓存、相似页查找、研究与自动收集循环整合为一个 MCP/REST 接口层，供编码 agent、自托管 agent 或嵌入 SDK 的应用调用。核心工具无需 API key，缓存、嵌入与模型存放在 ~/.wigolo/ 本地目录；research/agent 类合成功能可通过 Gemini/Anthropic/OpenAI/Groq 的 key 或本地 Ollama 获得 LLM 支持。安装通过 npx init 完成，要求 Node ≥ 22 与约 1.5 GB 磁盘，另提供 Docker、Homebrew、单文件二进制与 TypeScript/Python SDK 渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个工具覆盖 search/fetch/crawl/extract/cache/find_similar/research/agent/diff/watch
- 多引擎搜索（18 个直连适配器）+ 端上重排与可解释逐结果评分
- 同一进程提供 MCP、REST（含 OpenAPI 3.1）、CLI、交互 shell 与 TS/Python SDK
- 默认无 key：核心工具走公共引擎，重排与嵌入在端上运行

## 适用场景

- 给 Claude Code/Cursor 等编码 agent 接入可核查出处的网络搜索
- 自托管 agent 通过 REST API 调用抓取与结构化抽取
- 在本地缓存中检索已见页面并监测网页变更
- 无云依赖环境下让 agent 自主完成网页研究任务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L33: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L5:  works with&nbsp;&nbsp;**Claude Code · Cursor · Codex · Gemini CLI · OpenCode · VS Code · Windsurf · Zed · Antigravi
> L145: The same ten tools serve every kind of agent, over whichever surface fits: MCP for coding agents, REST for everyth

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5493 --> 5583
    line [5511, 5516, 5500, 5533, 5536, 5539, 5540, 5541, 5543, 5544, 5548, 5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576]
```

2026-11-01 5,511 → 2026-12-04 5,576（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ae9779566ecd` · [字段定义](../../DATASET.md)*
