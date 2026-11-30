# weaviate/agent-skills

⭐ 105 · Python · BSD-3-Clause · 推送 2026-11-26 · [GitHub](https://github.com/weaviate/agent-skills) · 组织维护

**给用 Weaviate 构建 AI 应用的开发者提供 agent 技能包**

由 Weaviate 维护的 Agent Skills 仓库：以文件夹形式提供指令、脚本与资源，供 Claude Code、Cursor、GitHub Copilot 等支持 Agent Skills 格式的 agent 自动发现并调用。技能覆盖 Weaviate 数据库操作（创建/查询/导入集合，支持关键词、向量、混合检索）、端到端应用蓝图（多模态 PDF 摄取、RAG、Query Agent 聊天机器人）与最佳实践指南。通过 npx、Claude Code 插件管理器或 git clone 安装，需 Python 3.11+ 与 Weaviate Cloud 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供三类技能：Weaviate 数据库工具函数、端到端应用 Cookbooks、最佳实践指南
- 兼容任何支持 Agent Skills 格式的 agent（Claude Code、Cursor、Copilot 等）
- 支持关键词、向量、混合检索及多向量与 PDF 数据摄取
- 提供 /weaviate:quickstart 交互式引导配置环境

## 适用场景

- 让 agent 直接查询与管理我的 Weaviate 集合
- 按 Cookbooks 蓝图搭建多模态 RAG 或聊天机器人应用
- 按最佳实践指南编写和审查 Weaviate 应用代码

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Skills to help developers build and use AI agents with Weaviate more effectively. Each skill is a folder conta
> L7: Works with any agent that supports the Agent Skills format.
> L59: ## Available Skills

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/agent-skills 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-26", "2026-11-30"]
    y-axis "stars" 103 --> 106
    line [104, 105, 105]
```

2026-10-28 104 → 2026-11-30 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a38404754ada` · [字段定义](../../DATASET.md)*
