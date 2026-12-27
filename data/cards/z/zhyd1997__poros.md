# zhyd1997/poros

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zhyd1997/poros) · [官网](https://poros-mcp.vercel.app) · 个人维护

**面向 AI agent 的多来源职位搜索引擎，支持 MCP 接入**

Poros 是一个可扩展的多数据源职位搜索引擎（v0.3.2），提供 CLI、stdio 与远程 Streamable HTTP 两种 MCP 服务器形态，供外部 AI agent 检索职位信息；内置 Trusted Provider Gateway 转发上游凭证，结果保留来源溯源、区分已确认事实与推断元数据，并逐来源报告执行状态。本地搜索不依赖数据库、Web 服务器或 LLM key；真实数据源需配置凭证或经 Gateway，依赖 Node.js 22.21.1+ 与 pnpm。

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

- CLI、stdio MCP、远程 Streamable HTTP MCP 三种运行形态
- 内置 9 个真实职位来源与 mock 离线来源
- 结果保留来源溯源并区分事实与推断元数据
- Trusted Provider Gateway 经 Cloudflare Service Binding 或 HTTPS 接入

## 适用场景

- 让 Claude Code/Cursor 等 agent 通过 MCP 搜索职位
- 本地离线体验职位搜索（mock/fixture 模式）
- 自托管统一聚合多个职位站的检索结果

## 场景标签

 · 领域:求职/开发者工具

## 证据(README 行号)

> L3: Poros (πόρος, “a way forward”) is an extensible, agent-agnostic, multi-provider job search engine (`v0.3.2`). Run it
> L27: - **External Agent Integration Guides**: `docs/agents/README.md` (Claude Code, Codex, Cursor / Cursor Cloud Agents,

## 星数曲线

```mermaid
xychart-beta
    title "zhyd1997/poros 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 16
    line [5, 7, 11, 12, 13, 14, 15, 15]
```

2026-12-09 5 → 2026-12-27 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `5dd086dec6f5` · [字段定义](../../DATASET.md)*
