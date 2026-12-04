# moonlight-lupin/agent-skills

⭐ 137 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/moonlight-lupin/agent-skills) · [官网](https://hermes-agent.nousresearch.com) · 个人维护

**面向 Hermes Agent 的跨领域 agent 技能与插件集合**

按领域组织的 AI agent 技能库：研究（deep-research、实体调查、RAG 检索）、创意（fal.ai 图像/视频流水线）、生产力（文档转换、决策日志、收据整理）、agent-ops（日志分析、token 开销审计、技能治理）等 30 余个技能，每个技能自包含于独立文件夹、可按需选取安装。另附 Hermes Agent 插件：BM25 技能检索、对话历史转 markdown wiki（lumen）、技能创建管控（assay）。技能编写基于 Hermes 的 SKILL.md 格式与工具架构，但工作流可映射到其他 agent 平台。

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

- 30+ 自包含技能，按 research/creative/productivity/devops/agent-ops 等领域组织
- skill-retrieval 插件以 BM25 检索替代全量技能列表注入，降低输入 token 开销
- lumen 插件将对话历史与记忆维护为带来源归属的 markdown wiki
- 技能可移植：映射工具名后可适配 Claude Code、Codex、LangGraph 等平台

## 适用场景

- 为 Hermes Agent 补充研究与生产力类工作流技能
- 技能库变大后用 BM25 检索按轮次注入最相关技能
- 把 agent 对话历史整理成带引用的 wiki 知识库
- 将现有技能工作流迁移到其他 agent 平台

## 场景标签

`RAG` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A collection of AI agent skills built for Hermes Agent, organised by domain. Each skill is self-contained in its own
> L9: > **Portability:** These skills are written for Hermes's tool architecture (`web_search`, `web_extract`, `terminal`,
> L63: Beyond skills, the repo ships installable Hermes Agent plugins under `plugins/`.

## 星数曲线

```mermaid
xychart-beta
    title "moonlight-lupin/agent-skills 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 109 --> 139
    line [113, 114, 111, 120, 121, 123, 128, 131, 132, 133, 135, 136, 137, 137]
```

2026-11-01 113 → 2026-12-04 137（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `c78323802222` · [字段定义](../../DATASET.md)*
