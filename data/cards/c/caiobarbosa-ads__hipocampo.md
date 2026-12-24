# caiobarbosa-ads/hipocampo

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/caiobarbosa-ads/hipocampo) · 个人维护

**给 AI Agent 共享长期记忆的自托管 MCP 服务器**

自托管的长期记忆服务：MCP 服务器与 API 用 PostgreSQL+pgvector 存储记忆，同时按语义与文本混合检索，向量由本地 BGE-M3 模型计算；附 Web 仪表盘（记忆/健康/备份/安装四个界面，支持英/葡/西三语）。通过 hooks 与规则为 Claude Code、Codex、Antigravity 接入记忆，夜间自动策展人归档过期与冗长记忆而不删除。默认全本地模型运行，可选配置 Anthropic key 以获得更精确的重排与整理。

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

- MCP 服务器+API，PostgreSQL/pgvector 混合检索
- 向量与重排默认本地计算（BGE-M3、bge-reranker-v2-m3），无 key 即可运行
- 仪表盘一键把 MCP、hooks 与记忆规则接入 Claude Code/Codex/Antigravity
- CI 上以 29 条三语虚构记忆与 36 个问题做检索质量回归测试

## 适用场景

- 让多个 Agent 跨会话读取和写入同一份记忆
- 本地或自建服务器上私有化托管 Agent 记忆
- 维护 Agent 长期记忆的备份与恢复

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Long-term memory for AI agents. Claude Code, Codex and Antigravity write to and search the same memory over MCP, so 
> L13: - **MCP server and API** (`app/`): stores memories in PostgreSQL with pgvector and searches by meaning and by text 
> L53: In the dashboard's **Install** tab, use **Copy request** and paste the text into Claude Code, Codex or Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "caiobarbosa-ads/hipocampo 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ba7c923795b1` · [字段定义](../../DATASET.md)*
