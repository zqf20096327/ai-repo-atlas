# 2389-research/claude-plugins

⭐ 112 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/2389-research/claude-plugins) · [官网](https://2389.ai/research/products/skills-marketplace/) · 组织维护

**面向 Claude Code 用户的插件与 MCP 服务器集合（37 个）**

2389 团队维护的 Claude Code 插件市场仓库，收录 37 个插件与 MCP 服务器，分为元插件、开发、测试与质量、商业与策略、实用工具、MCP 服务器六类。功能涵盖并行探索、迭代精炼、二进制逆向工程、结构化决策、PR 助手、会议纪要等。插件可通过 vercel-labs/skills 的 npx 命令在任意 agent（Claude Code、Cursor、Codex 等）安装，也可在 Claude Code 内通过 /plugin 命令添加市场后安装；4 个 MCP 服务器仅支持 Claude Code 安装。新增插件需按 marketplace.json 格式提交。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个插件与 4 个 MCP 服务器，按开发/测试/商业/工具分类
- 通过 npx skills add 在任意 agent 一条命令安装插件
- thrifty 插件采用分层委托：Sonnet 规划、Haiku 执行并自验证
- 提供 marketplace.json 标准结构供社区添加插件

## 适用场景

- 给 Claude Code 添加 TDD、代码审查、PR 助手等开发工作流插件
- 在 Cursor/Codex 等 agent 中安装同一套技能
- 用 subagent 面板对项目做多视角审查

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: 37 plugins and MCP servers for Claude Code — parallel exploration, iterative refinement, binary reverse engineering,
> L11: Install any plugin in **any agent** (Claude Code, Cursor, Codex, …) with vercel-labs/skills:

## 星数曲线

```mermaid
xychart-beta
    title "2389-research/claude-plugins 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-17", "2026-12-19"]
    y-axis "stars" 102 --> 113
    line [103, 104, 106, 107, 108, 109, 110, 111, 112, 112]
```

2026-11-20 103 → 2026-12-19 112（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc9518c6f07e` · [字段定义](../../DATASET.md)*
