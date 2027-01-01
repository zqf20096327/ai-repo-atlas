# joshuaswarren/remnic

⭐ 262 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/joshuaswarren/remnic) · [官网](https://remnic.ai) · 个人维护

**给 AI Agent 提供本地优先的共享记忆与上下文存储**

Remnic 是面向 AI Agent 的本地记忆与上下文基础设施：记忆以带 YAML frontmatter 的 markdown 文件存于本地磁盘，辅以 JSON/SQLite 状态，不依赖外部数据库服务。核心机制包括混合检索（BM25 + 向量 + 重排序）、图谱召回、记忆价值评分、逐条结果溯源与时间性替代；通过 MCP 与 HTTP 接口供 OpenClaw、Claude Code、Cursor 等多客户端读写同一记忆库，支持自动抽取与按需注入上下文。README 内含两个活动作品（What Helps Me 支持护照、Remnic Relay 人工审批纠错循环）的演示与验证流程，运行验证包要求 Linux 与 Node.js 22.12+。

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

- markdown 文件为事实源，检索索引可从磁盘完全重建
- 混合检索（BM25 + 向量 + 重排序）与图谱召回、记忆价值评分
- 多客户端共享同一记忆库（MCP 客户端、HTTP 接口）
- 时间性替代与后台合并，保留过期事实的历史版本

## 适用场景

- 让多个 Agent 共享同一份用户偏好与项目上下文
- 对 Agent 的错误认知做人工审批式纠错并验证传播
- 查看每条召回记忆的来源以核验 Agent 使用的上下文

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source, local-first memory and context for AI agents. One memory store, every agent.
> L28: - **Your files, your machine.** Memory records are plain markdown files with YAML frontmatter on your disk. Remnic 
> L29: - **One memory across every tool.** OpenClaw, Claude Code, Codex CLI, Cursor, ChatGPT (developer mode), Hermes, Rep
> L31: - **Sharp retrieval.** Hybrid search (BM25 + vector + reranking) over rebuildable indexes, with graph recall, memor

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/remnic 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 239 --> 264
    line [241, 243, 244, 245, 246, 247, 249, 251, 252, 253, 254, 256, 257, 258, 262, 262]
```

2026-12-03 241 → 2027-01-01 262（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `051f96ed74e9` · [字段定义](../../DATASET.md)*
