# agent-sh/agnix

⭐ 531 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**为 AI 编码助手配置文件提供 lint 校验与自动修复的工具**

Rust 编写的 linter/LSP，面向 AI 编码助手配置：789 条规则校验 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 等配置文件，覆盖 Claude Code、Codex CLI、Cursor、Copilot、Kiro、OpenCode 等工具并按 S-D 分级维护，规则来自官方规范与真实损坏模式，支持安全模式自动修复。以 CLI、编辑器插件（VS Code/JetBrains/Neovim/Zed）、GitHub Action、MCP server 与 WASM 绑定形式提供。npm 包自 0.63.0 起更名为 @avifen/agnix，旧包停更于 0.62.0；另有浏览器 Playground 免安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 789 条规则校验 CLAUDE.md/AGENTS.md/SKILL.md/hooks/MCP 配置
- 含 --fix 自动修复与 GitHub Action 集成
- VS Code/JetBrains/Neovim/Zed 编辑器插件与 LSP 支持
- CLI、MCP server、WASM 多种分发形态

## 适用场景

- CI 中校验仓库里的 agent 配置文件格式
- 排查 skills 不触发、配置字段写错的问题
- 多工具（Cursor+Claude Code+Copilot）栈的配置一致性检查

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L3:  Lint agent configurations before they break your workflow
> L18:  Catch broken agent configs before your AI tools silently ignore them. 789 rules across Claude Code, Codex CLI, Ope
> L18:  Catch broken agent configs before your AI tools silently ignore them. 789 rules across Claude Code, Codex CLI, Ope

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 496 --> 534
    line [499, 500, 501, 503, 506, 508, 511, 512, 514, 513, 515, 516, 517, 518, 521, 522, 524, 527, 529, 531, 531]
```

2026-11-27 499 → 2026-12-26 531（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d7748b570b88` · [字段定义](../../DATASET.md)*
