# lennney/agent-search-mcp

⭐ 115 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/lennney/agent-search-mcp) · [官网](https://take-a-deep-breath0.com/en/agent-search-mcp) · 个人维护 · 中文 README

**给 AI agent 提供免密钥中英文网页搜索的 MCP 服务器与 CLI**

Node.js 实现的 MCP 服务器与命令行工具，聚合 20 个搜索适配器（12 个零密钥、8 个可选 API），面向中文与英文网页检索。返回带独立来源计数、预算与部分失败的证据包；路由策略含 free_first/free_only/quality_escalation/paid_first，请求与证据预算约束输出规模。通过 stdio 或 Streamable HTTP 接入 MCP 客户端，无需浏览器、数据库、Python 或搜索 API 账号；可选语义去重/重排需 Python 与 Model2Vec。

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

- 20 个适配器：12 个零密钥源（DuckDuckGo/搜狗/百度/必应等）+ 8 个可选 API 提供商
- Search Evidence Packet：记录 stop_reason、quality_gate、budget 与 partialFailures
- 四种路由策略与请求/证据双重预算控制成本
- 7 个 MCP 工具，含 URL 提取 Markdown、GitHub README/CSDN/掘金文章抓取

## 适用场景

- 为 Claude Desktop/Cursor 等 MCP 客户端提供免密钥的中英文网页搜索
- 要求每条检索结果可见来源与失败原因的 agent 工作流
- 控制 token 与 API 成本的 agent 搜索接入
- 抓取并提取指定 URL 或中文技术社区文章为 Markdown

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Node.js MCP server and CLI for English and Chinese web search.**
> L5: Agent Search MCP starts without an API key. It returns compact multi-source
> L88: |Lightweight self-hosting|Pure Node.js runtime with stdio, Streamable HTTP, and CLI access|

## 星数曲线

```mermaid
xychart-beta
    title "lennney/agent-search-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 112 --> 117
    line [114, 113, 115, 116, 115, 115]
```

2026-12-02 114 → 2027-01-01 115（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7c27b0a00eef` · [字段定义](../../DATASET.md)*
