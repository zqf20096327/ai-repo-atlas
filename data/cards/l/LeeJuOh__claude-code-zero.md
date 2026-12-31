# LeeJuOh/claude-code-zero

⭐ 52 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/LeeJuOh/claude-code-zero) · 个人维护

**为 Claude Code 提供插件与技能的市场仓库**

作者在使用编码 agent 过程中沉淀的个人插件与技能合集，以 Claude Code 插件市场形式组织，收录 pr-for-humans、writing、codex-advisor、worktree-plus、vision-powers、skill-creator-pro 等插件，另含 toolbox 与 notebooklm-connector 工具。技能可跨 Claude Code、Codex、Antigravity 使用。安装走官方 /plugin marketplace 流程或 npx skills 仅装技能；README 单列了已弃用但可安装的插件清单（claw-mo、claw-mux 等 4 个）。MIT 许可。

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

- 含 PR 描述生成、代码评审二验、写作辅助、worktree 配置同步等约 20 个技能
- 技能兼容 Claude Code、Codex 与 Antigravity 三类 agent
- 提供 plugin marketplace 与 npx skills 两种安装方式
- 标注 4 个已弃用但仍可安装的插件

## 适用场景

- 给 Claude Code 增加开箱可用的 PR 评审与写作技能
- 在多个 worktree 间自动同步 .env 等本地配置
- 在 Claude Code 中直接查询 NotebookLM 笔记本

## 场景标签

`编码 Agent` `代码审查` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L5: > Personal plugins and skills I built from what I needed while using coding agents.
> L79: |Plugin marketplace|Skills, hooks, agents, MCP servers, and scripts|Recommended. Choose the marketplace for a full 
> L110: Plugins that also support Codex or Antigravity include those install commands in their own README.

## 星数曲线

```mermaid
xychart-beta
    title "LeeJuOh/claude-code-zero 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 51 --> 54
    line [52, 53, 52, 52]
```

2026-12-02 52 → 2026-12-31 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eadf117a9b11` · [字段定义](../../DATASET.md)*
