# weaviate/agent-skills

⭐ 107 · Python · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/weaviate/agent-skills) · 组织维护

**给 Weaviate 开发者的 Agent 技能集，让 AI 助手准确操作 Weaviate**

Weaviate 官方发布的 Agent Skills 仓库：每个技能是一个包含指令、脚本和资源的文件夹，可被 Claude Code、Cursor、GitHub Copilot 等支持 Agent Skills 格式的 agent 自动发现，用于更准确地操作 Weaviate。技能覆盖集合创建、聚合与元数据探索、关键词/向量/混合检索、多向量与 PDF 数据导入、Query Agent 调用；Cookbooks 提供多模态 PDF 摄取、Agentic RAG、聊天机器人等端到端蓝图；另有 schema 设计、批量导入与检索最佳实践指南。安装支持 npx skills、Claude Code 插件管理器或手动 clone；要求 Python 3.11+ 与 Weaviate Cloud 实例，外部 provider 密钥可自动检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能覆盖集合管理、关键词/向量/混合检索、多向量与 PDF 导入
- Cookbooks 提供端到端应用蓝图（Agentic RAG、Query Agent 聊天机器人等）
- 三种安装方式：npx skills、Claude Code 插件管理器、手动 clone
- 附 Weaviate 应用代码最佳实践与交互式 quickstart 入门命令

## 适用场景

- 在 Claude Code/Cursor 中直接让 agent 查询和管理我的 Weaviate 集合
- 按蓝图搭建多模态 PDF 摄取或 Agentic RAG 应用
- 让 agent 按 Weaviate 最佳实践编写 schema 和导入代码

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: Agent Skills to help developers build and use AI agents with Weaviate more effectively. Each skill is a folder conta
> L7: Works with any agent that supports the Agent Skills format.
> L63: Utility functions for the agent to directly interact with a Weaviate database.

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/agent-skills 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 103 --> 108
    line [104, 105, 106, 107, 107]
```

2026-11-12 104 → 2026-12-11 107（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d621ccabd84a` · [字段定义](../../DATASET.md)*
