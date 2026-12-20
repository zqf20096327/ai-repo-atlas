# mirabase/mirabase

⭐ 914 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**给 AI agent 与团队提供带记忆的版本化上下文系统**

开源（Apache-2.0）的 AI agent 上下文系统：一个引擎在同份数据上维护版本化文件系统、可搜索知识库与长期记忆，Context Compiler 按任务的 token 预算返回带引用的上下文包；文件变更后台更新记忆，每条记忆引用源版本与句子，可通过 mirabase web 控制台的交互图追溯。支持自托管（Docker 快速启动、Kubernetes、Helm）或使用运行同一引擎与 API 的 Mirabase Cloud。接入方式包括 MCP、REST API 及 TypeScript/Python/Go SDK，并提供从 Mem0、Zep、Letta 等系统迁移数据的 CLI 工具。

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

- Context Compiler 按任务生成带引用、限 token 预算的上下文包
- 版本化文件系统：每次变更生成不可变版本，可 diff 与回退
- 长期记忆引用源文件版本与句子，文件变更后自动更新
- 提供 @mirabase/migrate 从 Mem0/Zep/Letta 等系统一键导入

## 适用场景

- 让团队中多个 agent 共享同一份文件、知识与记忆
- 压缩输入 token 同时保持问答准确率的上下文检索
- 把既有记忆系统的数据连同来源一并迁移过来
- 追溯 agent 使用的记忆到源文件的具体版本与句子

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L92: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L117:  Where should Mirabase run? On your machine (Docker) → Local starter: Let Claude Code or Codex set it up for you /

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 997
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914]
```

2026-12-10 78 → 2026-12-20 914（+836）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `164a845f5b99` · [字段定义](../../DATASET.md)*
