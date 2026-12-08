# agent-sh/agnix

⭐ 513 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/agent-sh/agnix) · 个人维护

**AI 编码助手配置的校验器：检查 agent 配置文件错误**

面向 AI 编码助手工作流的配置校验工具，以 CLI、LSP 与编辑器插件形式提供，共 787 条规则，覆盖 Claude Code、Codex CLI、Cursor、Copilot、Kiro、OpenCode 等工具的 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 等配置文件。按规则类别区分安全修复与全部修复，附带 GitHub Action 用于 CI 集成，并提供浏览器 Playground 在线试用。核心为 Rust workspace 多 crate 架构，含 WASM 绑定。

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

- 787 条规则校验 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 等 agent 配置文件
- 覆盖 Claude Code、Codex CLI、Cursor、Copilot、Kiro 等 13 类工具的配置格式
- 提供 VS Code、JetBrains、Neovim、Zed 编辑器插件与 GitHub Action
- 支持 --fix 自动修复，区分安全修复与全部修复模式

## 适用场景

- 提交前校验团队的 Claude Code / Cursor 配置避免格式错误
- 在 CI 中用 GitHub Action 自动检查 agent 配置变更
- 在编辑器内实时诊断 agent 配置文件问题

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L3:  Lint agent configurations before they break your workflow
> L18:  Catch broken agent configs before your AI tools silently ignore them. 787 rules across Claude Code, Codex CLI, Ope

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 469 --> 518
    line [473, 477, 478, 479, 483, 484, 485, 487, 490, 491, 493, 494, 497, 499, 500, 501, 503, 506, 508, 511, 512, 514, 514]
```

2026-11-08 473 → 2026-12-08 514（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b6ba7e0dd725` · [字段定义](../../DATASET.md)*
