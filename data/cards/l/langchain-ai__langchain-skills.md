# langchain-ai/langchain-skills

⭐ 1,379 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/langchain-ai/langchain-skills) · 组织维护

**为编码 agent 提供 LangChain/LangGraph/LangSmith 开发技能包**

以 Agent Skills 规范形式发布的技能插件，为构建 Deep Agents、LangGraph、LangChain 应用及用 LangSmith 评测提供操作指南，并通过 MCP 连接官方文档与 API 参考。支持 Claude Code、Codex、Deep Agents Code 以插件方式安装，也支持 `npx skills` 独立安装到 Claude Code、Cursor、Windsurf 等兼容 agent。文档访问与插件安装无需模型 API key；项目处于早期开发阶段，API 与技能内容可能变动。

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

- 以插件与独立技能两种方式安装到多种编码 agent（Claude Code/Codex/Deep Agents Code/Cursor/Windsurf）
- 插件安装注册 langchain-docs 与 langchain-reference 两个文档 MCP 服务器，MCP 不可用时技能仍可工作
- 覆盖 Deep Agents 构建、LangSmith 追踪/评测/实验等技能，并整合原 langsmith-skills 的技能
- 提供 install.sh/install.ps1 安装器与市场自动更新机制

## 适用场景

- 在 Claude Code 或 Codex 中让编码 agent 按官方最佳实践构建 LangChain/LangGraph 应用
- 用 LangSmith CLI 与技能配合做 agent 追踪与评测实验
- 离线环境下让 agent 依据本地安装的技能文档工作

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Opinionated skills for building applications with Deep Agents, LangGraph, and
> L13: ## Supported Coding Agents
> L16: including Deep Agents Code, Claude Code, Cursor, and Windsurf, the skills can

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langchain-skills 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1321 --> 1384
    line [1326, 1332, 1334, 1337, 1340, 1341, 1343, 1348, 1349, 1352, 1354, 1355, 1358, 1359, 1361, 1363, 1365, 1368, 1370, 1373, 1376, 1377, 1379, 1379]
```

2026-11-08 1,326 → 2026-12-08 1,379（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `78c6e434c32e` · [字段定义](../../DATASET.md)*
