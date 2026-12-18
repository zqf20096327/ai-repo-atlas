# langchain-ai/langchain-skills

⭐ 1,397 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/langchain-ai/langchain-skills) · 组织维护

**为编码 Agent 提供 LangChain/LangGraph/LangSmith 开发技能包**

LangChain 官方发布的技能插件仓库，为 Deep Agents、LangGraph、LangChain 应用开发及 LangSmith 评测、Harbor 基准工程提供指导性技能，并通过 MCP 连接官方文档与 API 参考。支持 Claude Code、Codex、Cursor、Windsurf、Deep Agents Code 等符合 Agent Skills 规范的编码 Agent，安装方式包括插件市场、npx skills、克隆仓库运行 install.sh/install.ps1。项目声明处于早期开发阶段，API 与技能内容可能变化。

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

- 插件安装注册 langchain-docs 与 langchain-reference 两个文档 MCP 服务器
- 支持 Claude Code/Codex/Deep Agents Code 插件市场及 npx skills 多种安装路径
- 可选配置 LangSmith CLI 以查询和管理授权工作区
- 自带从旧版独立技能（langsmith-skills 等）迁移的流程

## 适用场景

- 在 Claude Code 等编码 Agent 中获得 LangChain/LangGraph 官方开发指导
- 让 Agent 直接查阅 LangChain 官方文档与 API 参考
- 通过技能指导完成 LangSmith 追踪与评测工程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Opinionated skills for building applications with Deep Agents, LangGraph, and
> L13: ## Supported Coding Agents
> L16: including Deep Agents Code, Claude Code, Cursor, and Windsurf, the skills can

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langchain-skills 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1344 --> 1400
    line [1348, 1349, 1352, 1354, 1355, 1358, 1359, 1361, 1363, 1365, 1368, 1370, 1373, 1376, 1377, 1379, 1381, 1383, 1384, 1385, 1391, 1396]
```

2026-11-19 1,348 → 2026-12-18 1,396（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d12d3ed2bde9` · [字段定义](../../DATASET.md)*
