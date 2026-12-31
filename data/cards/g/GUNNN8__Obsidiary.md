# GUNNN8/Obsidiary

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/GUNNN8/Obsidiary) · [官网](https://www.npmjs.com/package/@gunnn8/obsidiary) · 个人维护 · 中文 README

**为 AI Agent 提供基于本地 Obsidian 笔记库的长期记忆与知识图谱**

将本地 Obsidian Vault 转为多个 AI Agent 共享的长期记忆与知识图谱：以 Markdown + YAML frontmatter + wikilinks 为单一事实来源，检索层组合 CJK BM25、FTS5 trigram、HippoRAG 式 Personalized PageRank 多跳激活与可选语义向量；支持双时间线事实演进与 SQLite 快照回滚，Auto-Dream 后台整合按三级模型路由。通过 MCP 或 CLI 接入 Antigravity、DeepSeek Harness、Claude Code、Claude Desktop、Codex CLI 五类客户端，凭据仅存本地配置文件，私有笔记被多层级阻断读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 为单一事实来源，手写无 frontmatter 的笔记可被宽容索引
- 混合检索：CJK BM25 + FTS5 trigram + PPR 多跳图激活 + 可选 Ollama/OpenAI 兼容 embeddings
- 双时间线事实演进与零 .git 的 SQLite 快照历史与一键恢复
- private/local-only 笔记与工作区可阻断云端 embedding 与 LLM 外呼

## 适用场景

- 让 Claude Code/Codex 等 CLI Agent 跨会话记住偏好与架构决策
- 在 Obsidian 中以图谱视图浏览 Agent 积累的知识
- 为敏感项目建立物理隔离的独立记忆库
- 本地化运行 embedding 与整理流程，避免笔记外发云端

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Obsidiary** turns a plain local **Obsidian Vault** (default `~/ObsidiaryVault`, plus optional 1-to-1 isolated **W
> L24: - **Hybrid Local Retrieval + PPR + V2 Semantic Embeddings**:
> L73: |**Antigravity**|Native plugin (`mcp_config.json`)|`SessionStart` + `PreInvocation` hooks|`Stop` hook + MCP Idle + 

## 星数曲线

```mermaid
xychart-beta
    title "GUNNN8/Obsidiary 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4446ad0e5b56` · [字段定义](../../DATASET.md)*
