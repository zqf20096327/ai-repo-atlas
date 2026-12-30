# joshuaswarren/remnic

⭐ 262 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/joshuaswarren/remnic) · [官网](https://remnic.ai) · 个人维护

**给 AI agent 提供本地优先的共享记忆与上下文存储**

以本地 markdown 文件为事实来源的 agent 记忆层：记录对话、抽取持久知识并按需注入上下文，多 agent 客户端读写同一存储。检索采用 BM25+向量+重排的混合搜索，附带图谱召回、记忆价值评分与逐条溯源；索引可从磁盘重建。提供 MCP 与 HTTP 访问通道，含人工审批的记忆纠错流程（Relay）与基准评测框架。README 未给出通用安装命令，主要展示两个 Build Week 演示项目的运行方式。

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

- markdown 文件+YAML frontmatter 存储记忆，无需外部数据库服务
- 混合检索（BM25+向量+重排）与逐条溯源
- 多个 agent 客户端（OpenClaw、Claude Code、Codex CLI 等）共享同一记忆库
- 人工审批的记忆纠错循环与可验证回执

## 适用场景

- 让多个 agent 工具共享同一份用户偏好与项目上下文
- 跨会话保留调试与研究结论，避免重复解释
- 对 agent 记忆中的过时结论做人工审批式更正

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source, local-first memory and context for AI agents. One memory store, every agent.
> L29: - **One memory across every tool.** OpenClaw, Claude Code, Codex CLI, Cursor, ChatGPT (developer mode), Hermes, Rep
> L31: - **Sharp retrieval.** Hybrid search (BM25 + vector + reranking) over rebuildable indexes, with graph recall, memor

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/remnic 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 233 --> 264
    line [235, 236, 241, 243, 244, 245, 246, 247, 249, 251, 252, 253, 254, 256, 257, 258, 262]
```

2026-12-01 235 → 2026-12-30 262（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ddffb6cf0d52` · [字段定义](../../DATASET.md)*
