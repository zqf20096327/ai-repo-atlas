# 2389-research/claude-plugins

⭐ 109 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/2389-research/claude-plugins) · [官网](https://2389.ai/research/products/skills-marketplace/) · 组织维护

**为 Claude Code 等 agent 提供的插件与 MCP 服务器合集**

2389 团队维护的 Claude Code 插件市场仓库，收录 36 个插件与 4 个 MCP 服务器，覆盖开发（CSS/Firebase/iOS）、测试质量（并行探索、Bug 打分、端到端测试）、业务策略（会议摘要、决策推演）、二进制逆向工程等类别。安装方式支持 npx skills 命令（适用 Claude Code、Cursor、Codex 等 agent）与 Claude Code 原生 /plugin 命令；4 个 MCP 服务器仅限 Claude Code 安装。新增插件需按 marketplace.json 格式登记并运行 npm run generate 更新站点。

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

- 36 个插件按元插件、开发、测试质量、业务策略、工具类组织
- 4 个 MCP 服务器：journal、socialmedia、slack-mcp、agent-drugs
- npx skills add 一条命令在任意 agent 中安装插件
- 分层的模型委派插件（Sonnet 规划、Haiku 执行）

## 适用场景

- 在 Claude Code 中扩展开发、测试与代码审查工作流
- 用插件市场分发团队自建的 agent 技能
- 为二进制逆向工程或 Linux 运维任务加载专用 agent 技能

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: 36 plugins and MCP servers for Claude Code — parallel exploration, iterative refinement, binary reverse engineering,
> L11: Install any plugin in **any agent** (Claude Code, Cursor, Codex, …) with vercel-labs/skills:

## 星数曲线

```mermaid
xychart-beta
    title "2389-research/claude-plugins 星数(近 12 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03"]
    y-axis "stars" 96 --> 110
    line [98, 99, 97, 101, 102, 103, 104, 106, 107, 108, 109, 109]
```

2026-10-31 98 → 2026-12-03 109（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1f32dca588b2` · [字段定义](../../DATASET.md)*
