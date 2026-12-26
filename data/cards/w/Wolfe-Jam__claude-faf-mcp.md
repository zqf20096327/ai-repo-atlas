# Wolfe-Jam/claude-faf-mcp

⭐ 24 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wolfe-Jam/claude-faf-mcp) · [官网](https://faf.one) · 个人维护

**给 Claude 用户持久化项目上下文的 MCP 服务器，生成 project.faf**

基于 Node 的 MCP 服务器，让 Claude 读取仓库文件，经 faf-cli 检测语言、框架与构建工具并打分，生成 IANA 注册格式（vnd.faf+yaml）的 project.faf；用户只需确认仓库无法推断的目标与六个 W。faf_sync 将其同步为 CLAUDE.md（可导入 AGENTS.md），faf_tri_sync 同步为 MEMORY.md。提供 Core 15 个 MCP 工具（FAF_TOOLS=all 时 30 个）与 2 个 prompt，支持 Claude Desktop 一键 .mcpb 安装或 npx 配置，需 Node 22+。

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

- 从仓库文件自动检测语言/框架/包管理器并打分，仅写入用户确认的内容
- faf_sync / faf_tri_sync 将 project.faf 同步为 CLAUDE.md 与 MEMORY.md
- Core 15 个 MCP 工具（FAF_TOOLS=all 时 30 个）+ 2 个 prompt
- 支持 Claude Desktop 一键 .mcpb 与 npx 两种接入方式

## 适用场景

- 在 Claude Code / Claude Desktop 中免去每次会话重复解释项目背景
- 为多 agent（Claude、Gemini、Grok、Cursor）维护统一的 .faf 项目上下文文件
- 通过 CLAUDE.md 导入 AGENTS.md 统一项目的 AI 指令文件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: The FAF MCP server for Claude. Claude reads your repo, writes `project.faf`, and asks you only what the repo can't 
> L17: claude mcp add faf -- npx -y claude-faf-mcp
> L111: **Composes faf-cli** (a dependency in package.json, with its floor version). Detection, scoring, the renders and e

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/claude-faf-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `38654a95e06f` · [字段定义](../../DATASET.md)*
