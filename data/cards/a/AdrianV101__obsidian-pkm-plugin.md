# AdrianV101/obsidian-pkm-plugin

⭐ 16 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AdrianV101/obsidian-pkm-plugin) · [官网](https://www.npmjs.com/package/obsidian-pkm) · 个人维护

**让 Claude Code 读写 Obsidian 仓库的 MCP 插件**

以 Claude Code 插件形式发布的 MCP 服务器（npm 包 obsidian-pkm），提供 20 个工具用于笔记创建、全文与语义搜索、wikilink 图谱遍历、frontmatter 元数据查询和跨会话活动日志；附带 3 个后台 agent、6 个 slash 命令技能与 2 个配置命令，并可用 npx 向导按 PARA 结构初始化仓库。需 Node.js >= 20 与 MCP 兼容客户端；语义搜索为可选功能，需自备 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个 MCP 工具：模板化写笔记、全文/语义搜索、frontmatter 查询、图谱 BFS 遍历
- 3 个自治 agent（vault-explorer / pkm-capture / link-auditor）与 6 个 slash 命令技能
- 每次工具调用带时间戳与会话 ID 的活动日志，实现跨会话记忆
- 14 个带校验 frontmatter 的笔记模板与 PARA 目录脚手架（npx obsidian-pkm init）

## 适用场景

- 在 Claude Code 中把决策、任务、研究笔记沉淀到 Obsidian 仓库
- 用语义搜索和图谱遍历查找已有知识而不只是关键词匹配
- 对仓库做链接健康审计、找孤岛笔记和断链

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: Under the hood, this Claude Code plugin provides 20 MCP (Model Context Protocol) tools for note creation, semantic 
> L21: Claude Code has built-in memory, but it's flat text files scoped to individual projects — no structure, no search b
> L132: - **An MCP-compatible client** such as Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "AdrianV101/obsidian-pkm-plugin 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `79ae2b9bd530` · [字段定义](../../DATASET.md)*
