# Balneario-de-Cofrentes/notion-cli-agent

⭐ 90 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Balneario-de-Cofrentes/notion-cli-agent) · [官网](https://www.npmjs.com/package/notion-cli-agent) · 个人维护

**面向 AI agent 的 Notion CLI：读写工作区、批量操作与自然语言查询**

Node.js 编写的 Notion 命令行工具，供需要读写 Notion 工作区的 AI agent 使用，也支持人类操作。核心机制包括：--llm 紧凑输出模式、notion find 自然语言转 Notion 过滤器、batch 单命令合并多操作以减少工具调用次数、工作区同步以名称替代 UUID。附带 AgentSkills 兼容的技能文件（渐进式加载）与 onboarding 技能，可自动发现数据库并缓存 ID。需要 Node.js 22.12+ 与 Notion 集成令牌；评论解决功能依赖 Notion 托管 MCP（Business/Enterprise）或非官方 web 会话。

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

- --llm 紧凑输出模式与 natural language → Notion filters 的 find 命令
- batch 命令单次 shell 调用执行多操作，减少 agent 工具调用次数
- AgentSkills 兼容技能文件，含渐进式加载与 onboarding 工作区映射
- Obsidian 双向导入导出、JSON/Markdown 备份、数据库健康检查与校验

## 适用场景

- 让 AI agent 代为查询和批量更新 Notion 数据库
- 将 Notion 页面与数据库导出到 Obsidian vault
- 对 Notion 数据库做统计、健康检查与缺失字段校验
- 批量备份整个数据库为 JSON 或 Markdown

## 场景标签

`知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: notion-cli-agent is designed to be used by AI agents that need to read and write Notion workspaces — natural languag
> L40: - **`--llm` mode** — compact, structured output optimized for agent consumption
> L22: ### Agent Skills (recommended)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c4ae570324c0` · [字段定义](../../DATASET.md)*
