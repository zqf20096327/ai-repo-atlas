# Balneario-de-Cofrentes/notion-cli-agent

⭐ 90 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Balneario-de-Cofrentes/notion-cli-agent) · [官网](https://www.npmjs.com/package/notion-cli-agent) · 组织维护

**面向 AI agent 的 Notion 命令行工具，读写工作区**

一个以 AI agent 为首要用户设计的 Notion CLI，通过 npm 全局安装后以 `notion` 命令运行，需要 Notion integration token。核心能力覆盖页面/数据库/块/评论/文件的增删改查、自然语言查询转 Notion 过滤器、单命令批量操作、JSON/CSV/Markdown 备份导入导出与 Obsidian 双向同步。面向 agent 的机制包括：`--llm` 紧凑输出模式、`skills/` 目录下的 AgentSkills 兼容技能文件（渐进式加载）、onboarding 技能将数据库映射到本地状态文件。限制：部分评论操作依赖 Notion Business/Enterprise 的 MCP，或走未受官方支持的 web 会话接口。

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

- `--llm` 输出模式与 `notion batch` 单次调用多操作，减少 agent 工具调用次数
- skills/ 目录提供 AgentSkills 兼容技能文件，核心 SKILL.md 渐进式加载参考文档
- onboarding 技能发现工作区数据库并缓存到本地，后续命令用名称代替 UUID
- 评论线程解析可经 Notion hosted MCP（Business/Enterprise）或浏览器 web 会话回退

## 适用场景

- 让 AI agent 直接读写和批量操作 Notion 工作区
- 把 Notion 页面与数据库导出同步到 Obsidian 库
- 对工作区数据库做健康检查、字段校验与 JSON/Markdown 备份
- 从页面内容中提取结构化字段并生成数据库操作提示词

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: notion-cli-agent is designed to be used by AI agents that need to read and write Notion workspaces — natural languag
> L24: This repo ships AgentSkills-compatible skill files in the `skills/` directory. Skills use **progressive disclosure*
> L38: ### Why a CLI over the Notion MCP/API?

## 星数曲线

```mermaid
xychart-beta
    title "Balneario-de-Cofrentes/notion-cli-agent 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 89 --> 93
    line [92, 91, 90, 90]
```

2026-12-03 92 → 2027-01-02 90（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9f162ef8e2b3` · [字段定义](../../DATASET.md)*
