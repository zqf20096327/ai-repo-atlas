# agent-sh/agnix

⭐ 508 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**面向开发者的 AI 编码助手配置校验器与 LSP**

agnix 提供 763 条规则校验 AI 编码助手的配置文件，覆盖 Claude Code、Codex CLI、OpenCode、Cursor、Copilot、Kiro 等工具的 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 配置等格式，并支持安全自动修复。以 Rust 实现，通过 npm/pip/Cargo/Homebrew/二进制发布，附带 VS Code、JetBrains、Neovim、Zed 编辑器插件、LSP 语言服务器、MCP 服务器、GitHub Action 与浏览器 Playground。按维护优先级分 S-D 五档管理工具支持，部分工具（Aider、Roo Code 等）已停止支持或移除。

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

- 763 条规则校验 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 等配置
- 内置安全自动修复（--fix / --fix-safe 模式）
- 提供 VS Code、JetBrains、Neovim、Zed 编辑器插件与 LSP
- 另有 MCP 服务器、WASM 绑定、GitHub Action 与浏览器 Playground

## 适用场景

- CI 中用 GitHub Action 校验仓库里的 agent 配置
- 编辑器内实时诊断并自动修复 Claude Code / Cursor 配置
- 团队统一维护多工具（Claude Code + Codex + Copilot）配置栈

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L3:  Lint agent configurations before they break your workflow
> L18:  Catch broken agent configs before your AI tools silently ignore them. 763 rules across Claude Code, Codex CLI, Ope
> L103: ## Supported Tools

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 22 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 452 --> 513
    line [462, 464, 457, 473, 477, 478, 479, 483, 484, 485, 487, 490, 491, 493, 494, 497, 499, 500, 501, 503, 506, 508]
```

2026-11-01 462 → 2026-12-04 508（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e7a2e71f5e23` · [字段定义](../../DATASET.md)*
