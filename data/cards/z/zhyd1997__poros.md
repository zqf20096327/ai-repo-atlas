# zhyd1997/poros

⭐ 16 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zhyd1997/poros) · [官网](https://poros-mcp.vercel.app) · 个人维护

**面向 AI agent 的多源职位聚合搜索引擎与 MCP 服务器**

Poros 是一个与具体 agent 无关的 Model Context Protocol 服务器与职位搜索引擎：通过统一请求模式向多个数据源发起职位搜索，执行跨源去重、硬过滤与软排序（带 confirmed/inferred/unknown/conflicting 不确定性标注），支持请求预算、超时、重试、取消与部分结果。本地搜索无需数据库、Web 服务器或 LLM key；可选用 Cloudflare Workers 部署远程 MCP 与凭据隔离网关，上游 API key 不进入 agent 环境。需 Node.js >=22.21.1 与 pnpm 构建，MIT 许可、可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多数据源统一搜索模式与基于证据的跨源去重合并
- compact/standard/full 三级投影的 MCP 工具集
- Trusted Provider Gateway 实现上游凭据与 agent 环境隔离
- 提供 stdio 本地与 Streamable HTTP 远程两种 MCP 传输方式

## 适用场景

- 让 IDE 中的 agent 通过 MCP 工具搜索并筛选职位信息
- 自托管网关统一管理多个求职数据源的 API 凭据
- 离线用 mock provider 检查返回模式与 CLI 输出格式

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Poros (πόρος — Ancient Greek for a *passage*, *resource*, or *way forward*) is an agent-agnostic, multi-provider job
> L9: Local searches need no database, web server, or LLM key. Cloudflare Workers power optional remote MCP and credential
> L105: |Transport|Package|Typical use|

## 星数曲线

```mermaid
xychart-beta
    title "zhyd1997/poros 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 17
    line [5, 7, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-09 5 → 2027-01-02 16（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `34b54c1112f9` · [字段定义](../../DATASET.md)*
