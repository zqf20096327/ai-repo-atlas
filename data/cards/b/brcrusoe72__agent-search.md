# brcrusoe72/agent-search

⭐ 95 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/brcrusoe72/agent-search) · [官网](https://pypi.org/project/agentsearch-client/) · 个人维护

**给 AI agent 用的自托管搜索 API 与 MCP 服务器**

在 SearXNG 之上包一层 FastAPI 服务：去重、跨引擎打分、分层内容抽取（含浏览器渲染、Wayback、Google Cache 等回退链）、查询扩展、域名信任评分、提示注入清洗与缓存，通过 /search、/read 等端点一次调用返回结果与正文。面向需要联网检索的 AI agent 场景，提供 MCP 服务器形态与 Docker 一键部署，也可本地原生运行（Python 3.11+ 与可用的 SearXNG 实例）。另含可选经 Tor 匿名化的私有栈与 bearer token 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 SearXNG，无需第三方搜索 API key，一条命令 Docker 部署
- 分层内容抽取链：直取、Readability、浏览器渲染、Wayback、Google Cache 等多级回退
- 多引擎去重打分、查询扩展、提示注入清洗、paywall 检测与失败记录
- 垂直模式直连 GitHub、arXiv、Crossref、Wikipedia、PyPI 等免 key 数据源

## 适用场景

- 给 agent 或 RAG 流程提供自托管的联网搜索与网页正文抽取
- 在无第三方搜索 API key 的环境下部署检索服务
- 需要经 Tor 匿名化出网的检索私有栈
- 按模式（代码/学术/新闻/参考）定向检索垂直数据源

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L3: Self-hosted search API for AI agents. Layered content extraction with isolated browser rendering. Optional Tor-anony
> L104: AgentSearch wraps SearXNG with a FastAPI layer that adds the pieces agents usually need on top of raw search: dedu
> L148: |`/search`|GET|Multi-engine web search with deduplication and scoring|

## 星数曲线

```mermaid
xychart-beta
    title "brcrusoe72/agent-search 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-23"]
    y-axis "stars" 88 --> 96
    line [89, 90, 91, 92, 93, 94, 95, 95]
```

2026-11-24 89 → 2026-12-23 95（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `c339715db0bf` · [字段定义](../../DATASET.md)*
