# mirabase/mirabase

⭐ 2,139 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**给 AI agent 提供跨会话共享的记忆与上下文系统**

开源的 AI agent 上下文系统（Apache-2.0），核心为 Context Compiler：将带版本的文件、可检索的知识库与长期记忆编译为单次任务引用的、受 token 预算约束的上下文包。文件每次修改生成不可变版本，支持 diff 与回滚；记忆条目引用来源版本与句子，文件变更后在后台更新。Claude Code、Codex、Cursor 等 MCP 客户端共享同一 Space，也可经 REST API 或 TypeScript/Python/Go SDK 接入。可 Docker 自托管或使用 Mirabase Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Context Compiler 按任务输出带引用、受 token 预算约束的上下文包
- 文件不可变版本管理，写入可携带 base 版本防止覆盖（412 拒绝）
- 记忆引用来源版本与句子，随文件变更后台更新
- 提供 npm/PyPI 上的 LangChain、LlamaIndex、CrewAI 等集成包

## 适用场景

- 让 Claude Code、Codex、Cursor 跨会话共享项目文件与记忆
- 自托管一套替代文件存储+向量检索+记忆库的统一 API
- 以本地 Ollama 或 provider key 配置记忆提取与引用回答

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L5: - **Who it is for:** People who want coding agents (Claude Code, Codex, Cursor) to share project files and memory ac
> L98: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 2345
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290, 1433, 1626, 1709, 1796, 2057, 2139]
```

2026-12-10 78 → 2026-12-31 2,139（+2,061）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `534ccfaf16b3` · [字段定义](../../DATASET.md)*
