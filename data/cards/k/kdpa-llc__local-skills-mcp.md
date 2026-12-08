# kdpa-llc/local-skills-mcp

⭐ 43 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/kdpa-llc/local-skills-mcp) · 组织维护

**让任意 MCP 客户端加载本地技能文件的服务器**

一个通用 MCP 服务器，从本地文件系统聚合 SKILL.md 技能并暴露给任意 MCP 兼容客户端。按优先级聚合内置技能与多个技能目录，采用懒加载（初始仅载入名称/描述，约 50 tokens/技能，完整内容按需读取），提供 search_skills、get_skill、get_skill_file、validate_skill、evaluate_skill 五个工具，支持热重载、符号链接目录发现与触发可靠性评估。需 Node.js 22+，npm 全局安装或源码构建，完全本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 懒加载机制：初始仅载入技能名称/描述（约 50 tokens/技能），完整内容按需读取
- 多目录聚合与优先级覆盖：内置技能、~/.claude/skills、./.claude/skills、./skills、$SKILLS_DIR
- 五个工具 API：搜索、加载、读取技能内文件、校验 SKILL.md、评估触发可靠性
- 热重载：技能的新增、编辑、删除即时生效，无需重启

## 适用场景

- 将写好的技能在 Claude Code、Cline、Continue.dev 等多个 MCP 客户端间复用
- 本地离线运行 MCP 服务器，技能内容不离开本地文件系统
- 用触发关键词组织专家技能，让 agent 在合适时机按需调用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L34: A **universal** Model Context Protocol (MCP) server that enables **any LLM or AI agent** to access expert skills fr
> L55: - **✨ Focused API** - Five tools: `search_skills` to discover skills on demand, `get_skill` to load one, `get_skill
> L179: 1. AI sees all available skill names/descriptions (auto-updated, ~50 tokens each)

## 星数曲线

```mermaid
xychart-beta
    title "kdpa-llc/local-skills-mcp 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-30", "2026-12-08"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-08 40 → 2026-12-08 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `39b47f6b96e8` · [字段定义](../../DATASET.md)*
