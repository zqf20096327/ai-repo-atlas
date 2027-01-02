# codewith-aditya/Tavilyd

⭐ 71 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/codewith-aditya/Tavilyd) · [官网](https://codewith-aditya.github.io/Tavilyd/) · 个人维护

**自托管 Tavily 兼容搜索/抓取 API，供 AI agent 使用**

用 Go 实现的自托管服务，复现 Tavily 的 /search、/extract、/map、/crawl、/research 接口，官方 Tavily SDK 改 base URL 即可接入；另提供 Exa 兼容 facade。检索经自托管 SearXNG，抽取走两级抓取（HTTP → 无头 Chromium），排序用 GPU 上的 cross-encoder 重排并提供 BM25 回退；支持快照溯源、PII 出站拦截与 prompt-injection 扫描、按 key 计费限流、MCP server（stdio/HTTP）供 Claude Desktop、Cursor 等调用。提供全栈与无 GPU/Redis 的最小 Docker Compose 两种部署档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tavily 与 Exa 双兼容 API，官方 SDK 改 base URL 即用
- GPU cross-encoder 重排 + BM25 回退，响应头标注排序引擎
- MCP server 将搜索/抓取/研究暴露为工具（stdio 与 HTTP）
- 快照 UID 溯源、PII 拦截与 prompt-injection 扫描

## 适用场景

- 为 agent 框架自托管搜索 API，避免第三方按次计费与限流
- 接入 Claude Desktop/Cursor 等 MCP 客户端调用搜索工具
- 本地小环境先跑 BM25 最小栈评估，再扩到全栈
- 需要可引用快照的检索审计场景

## 场景标签

`语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Self-hosted, Tavily-compatible search, extract, crawl and research for AI agents.
> L37: - **Same wire format.** `POST /search`, `/extract`, `/map`, `/crawl`, `/research` plus an Exa-compatible facade — t
> L78:  MCP server `cmd/mcp`: stdio and `-http :8090`, exposing search/extract/map/crawl/research

## 星数曲线

```mermaid
xychart-beta
    title "codewith-aditya/Tavilyd 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 47
    line [17, 45, 45]
```

2026-12-31 17 → 2027-01-02 45（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7d200147186a` · [字段定义](../../DATASET.md)*
