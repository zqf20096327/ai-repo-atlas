# langchain-ai/langchain-skills

⭐ 1,383 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/langchain-ai/langchain-skills) · 组织维护

**给编码 Agent 安装 LangChain/LangGraph 开发技能的插件与技能包**

为使用 Deep Agents、LangGraph、LangChain 构建应用的编码 Agent 提供技能包，并支持用 LangSmith 做评测、工程化 Harbor 基准。以 Claude Code/Codex/Deep Agents Code 插件形式分发，安装时注册官方文档与 API 参考两个 MCP 服务器；也支持 npx skills、install.sh/install.ps1 或克隆仓库方式仅装技能。插件安装不需模型提供商 API key；运行所构建的应用需自行配置所用模型提供商凭证。README 声明项目处于早期开发阶段，API 与技能内容可能变化。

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

- 支持 Claude Code、Codex、Deep Agents Code 的插件市场安装
- 安装即注册 langchain-docs 与 langchain-reference 两个文档 MCP 服务器
- 兼容 Agent Skills 规范的 Agent 可经 npx skills 免插件安装
- 提供从旧版散装技能（含 langsmith-skills）到插件的迁移路径

## 适用场景

- 让 Claude Code 等编码 Agent 掌握 LangChain/LangGraph 开发规范
- 在编码 Agent 中查询官方文档与 API 参考（含离线回退）
- 通过 LangSmith CLI 让本地 Agent 管理工作区与评测
- 把 Harbor 基准工程化纳入 Agent 开发流程

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: Opinionated skills for building applications with Deep Agents, LangGraph, and
> L13: ## Supported Coding Agents
> L16: including Deep Agents Code, Claude Code, Cursor, and Windsurf, the skills can

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langchain-skills 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1333 --> 1387
    line [1337, 1340, 1341, 1343, 1348, 1349, 1352, 1354, 1355, 1358, 1359, 1361, 1363, 1365, 1368, 1370, 1373, 1376, 1377, 1379, 1381, 1383, 1383]
```

2026-11-12 1,337 → 2026-12-11 1,383（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `22a66b895de8` · [字段定义](../../DATASET.md)*
