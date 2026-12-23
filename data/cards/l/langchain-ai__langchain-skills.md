# langchain-ai/langchain-skills

⭐ 1,406 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/langchain-ai/langchain-skills) · 组织维护

**为编码 agent 提供 LangChain/LangGraph/LangSmith 开发技能包**

面向 Deep Agents、LangGraph、LangChain 应用开发与 LangSmith 评测的技能插件，通过 Claude Code、Codex、Deep Agents Code 等编码 agent 的插件市场安装，或经 npx skills / install.sh / install.ps1 单独安装技能。插件安装附带 langchain-docs 与 langchain-reference 两个文档 MCP 服务器，并支持自动更新与旧版独立技能迁移；技能单独安装时不注册 MCP。README 声明项目处于早期开发阶段，API 与技能内容可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为 Claude Code/Codex/Deep Agents Code 提供插件市场安装与自动更新
- 插件附带官方文档与 API 参考 MCP 服务器
- 支持 npx skills、install.sh、install.ps1 等多种技能独立安装方式
- 包含旧独立技能（langsmith-skills 等）的迁移与重定向机制

## 适用场景

- 在 Claude Code 等 agent 中获取 LangChain/LangGraph 官方开发指导
- 用 LangSmith 技能辅助构建评测与追踪工作流
- 从旧版独立技能迁移到统一插件

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: Opinionated skills for building applications with Deep Agents, LangGraph, and
> L15: For agents that support the Agent Skills specification,

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langchain-skills 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1350 --> 1411
    line [1355, 1358, 1359, 1361, 1363, 1365, 1368, 1370, 1373, 1376, 1377, 1379, 1381, 1383, 1384, 1385, 1391, 1396, 1397, 1399, 1403, 1406, 1406]
```

2026-11-24 1,355 → 2026-12-23 1,406（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3d692e6f734f` · [字段定义](../../DATASET.md)*
