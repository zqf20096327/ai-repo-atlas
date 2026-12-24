# zosmaai/kosha

⭐ 5 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zosmaai/kosha) · [官网](https://zosmaai.github.io/kosha/) · 组织维护

**基于 MCP 的公司级 agent 共享记忆库（Postgres+pgvector）**

以一个 Postgres+pgvector 存储承载公司事实、教训与操作流程的记忆系统，通过 MCP 提供 whoami/remember/recall/profile 四个工具，agent 与人共同读写。写入经质量门控去重，知识修正采用 superseded 标记与链式追踪；recall 用向量+全文检索做 RRF 融合。服务端一条 docker compose 命令启动，仅经 Tailscale 私网访问；LLM/embedding 调用走 OpenAI 兼容端点，模型 id 需显式配置。附带 Next.js Web 界面（3D 记忆图谱、实体管理）与回填脚本。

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

- 四个 MCP 工具（whoami/remember/recall/profile），支持 pi、Claude Code、opencode 等 harness
- 写入带质量门控与去重，修正用 superseded 标记并链接到新条目
- 混合向量+全文检索（reciprocal-rank fusion），无图数据库、无队列
- Next.js Web 界面提供 3D 记忆图谱与设备审批

## 适用场景

- 让团队所有 agent 共享部署窗口、流程规范等事实记忆
- 沉淀 agent 犯过的错误（lesson）避免后续重蹈
- 通过回填脚本把既有会话 JSONL 导入为初始记忆
- 在 Web 图谱上浏览公司知识实体与修正链

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  The company's memory — one curated store that every agent and person draws from and writes back to.
> L7:  Available for the top agent harnesses — pi, Claude Code, opencode — and any MCP client. Postgres + pgvector, four M
> L105: 2. **MCP server** (`web/src/lib/mcp-tools.ts`) — the four tools, behind OAuth.

## 星数曲线

```mermaid
xychart-beta
    title "zosmaai/kosha 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-18 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8bf30a76a750` · [字段定义](../../DATASET.md)*
