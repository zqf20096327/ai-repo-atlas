# langchain-ai/langchain-skills

⭐ 1,396 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/langchain-ai/langchain-skills) · 组织维护

**为编程 Agent 提供 LangChain/LangGraph 开发技能包**

LangChain 官方发布的技能插件：为支持 Agent Skills 规范的编程 Agent（Claude Code、Codex、Cursor、Windsurf、Deep Agents Code）提供使用 Deep Agents、LangGraph、LangChain 构建应用、用 LangSmith 做评测、编写 Harbor 基准的指导内容。安装方式包括 Claude Code/Codex/Deep Agents Code 插件市场、npx skills 单技能安装、克隆仓库后运行 install.sh/install.ps1；插件安装额外注册 langchain-docs 与 langchain-reference 两个文档 MCP 服务器，仅装技能时不注册 MCP。构建出的应用运行时需自行配置模型提供方凭证。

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

- 以插件/技能形式为多种编程 Agent 提供 LangChain 生态开发指导
- 插件安装捆绑官方文档与 API 参考 MCP 连接
- 支持 npx skills、marketplace、克隆仓库三种安装路径
- 自带的 langsmith setup 可将技能复制到 Cursor/Codex 目录

## 适用场景

- 让 Claude Code 等 Agent 按 LangChain 官方最佳实践编写应用
- 开发时让 Agent 查询官方文档与 API 参考
- 用 LangSmith 技能做 Agent 追踪与评测实验

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Opinionated skills for building applications with Deep Agents, LangGraph, and
> L16: including Deep Agents Code, Claude Code, Cursor, and Windsurf, the skills can
> L109: Plugin installation registers two documentation MCP servers:

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langchain-skills 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1344 --> 1395
    line [1348, 1349, 1352, 1354, 1355, 1358, 1359, 1361, 1363, 1365, 1368, 1370, 1373, 1376, 1377, 1379, 1381, 1383, 1384, 1385, 1391, 1391]
```

2026-11-18 1,348 → 2026-12-17 1,391（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a8fbb93eac33` · [字段定义](../../DATASET.md)*
