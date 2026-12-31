# iosaka-co/hipocampo

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/iosaka-co/hipocampo) · 个人维护

**AI agent 共享长期记忆：自托管 MCP 记忆服务**

自托管的 AI agent 长期记忆层：MCP 服务器与 API 将记忆存入 PostgreSQL+pgvector，本机运行 BGE-M3 计算向量，同时按语义与文本混合检索。附带 Web 仪表盘（记忆/规则/健康/备份）、Claude Code 钩子集成与夜间自动整理的 curator。无 API key 时全本地模型运行；可选 Anthropic key 启用 Claude Haiku 重排与整理，但记忆文本会经其 API 传出。通过 Docker Compose 部署。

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

- MCP 服务器+API：PostgreSQL+pgvector 存储，语义与文本混合检索
- 向量由本地 BGE-M3 模型计算，默认路径无需外部 API key
- Web 仪表盘含记忆、规则、健康与备份/恢复（单事务全量替换）
- 夜间 curator 自动归档过期记忆并整理大段记忆，不删除内容

## 适用场景

- 让 Claude Code/Codex/Antigravity 跨会话、跨 agent 共享工作记忆
- 自托管环境下保存记忆数据，不外发向量
- 多台电脑通过服务器访问同一份 agent 记忆
- 在仪表盘中检索、备份与恢复记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Long-term memory for AI agents. Claude Code, Codex and Antigravity write to and search the same memory over MCP, so 
> L13: - **MCP server and API** (`app/`): stores memories in PostgreSQL with pgvector and searches by meaning and by text 
> L55: In the dashboard's **Install** tab, use **Copy request** and paste the text into Claude Code, Codex or Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "iosaka-co/hipocampo 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `71dcbb0636f9` · [字段定义](../../DATASET.md)*
