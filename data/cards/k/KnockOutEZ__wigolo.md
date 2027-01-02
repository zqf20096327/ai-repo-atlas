# KnockOutEZ/wigolo

⭐ 5,758 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**为 AI agent 提供本地无密钥的网页搜索/抓取/爬取工具层**

wigolo 是面向 AI agent 的本地优先网页工具层，以 MCP 服务器、REST API、CLI、交互式 shell 与 TypeScript/Python SDK 多种形态提供 search、fetch、crawl、extract、cache、find_similar、research、agent、diff、watch 十个工具。核心工具无需 API key，缓存、嵌入与配置留在本地 ~/.wigolo/。安装需 Node ≥22 与约 1.5GB 磁盘，init 下载浏览器引擎与端侧模型并做分组件健康检查。research/agent 工具依赖 LLM 合成引用答案，可选接 Gemini/Anthropic/OpenAI/Groq 或 ollama 保持全本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个工具经 MCP/REST/SDK/CLI 多入口提供
- 核心工具无 API key，数据留在 ~/.wigolo/，每次查询 $0
- search 支持 18 个直接适配器、rank fusion 与可解释评分
- init 提供分组件健康报告与逐 agent 的 MCP 配置写入

## 适用场景

- 为编码 agent 接入本地网页搜索与抓取能力
- 自托管 agent 通过 REST API 或 OpenAPI 契约调用网页工具
- 监控页面变更并通过 webhook 推送差异

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L45: Requires **Node ≥ 22** and ~1.5 GB of free disk on macOS, Linux, or Windows. Bare `init` sets up the local engine: 
> L70: Any provider works (`anthropic` · `openai` · `groq`), or stay fully local and keyless with `WIGOLO_LLM_PROVIDER=oll

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5556 --> 5776
    line [5576, 5574, 5576, 5578, 5580, 5581, 5582, 5594, 5609, 5619, 5630, 5660, 5706, 5718, 5725, 5732, 5736, 5738, 5747, 5749, 5757, 5758, 5758]
```

2026-12-04 5,576 → 2027-01-02 5,758（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `55036d75d69a` · [字段定义](../../DATASET.md)*
