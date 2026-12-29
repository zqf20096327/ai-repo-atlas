# agent-sh/agnix

⭐ 534 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**AI 编码助手配置的 linter 与 LSP：校验 CLAUDE.md/SKILL.md/MCP**

面向 AI 编码工具配置的校验工具：内置 789 条规则，覆盖 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 配置等 agent 配置文件，支持自动修复，以 CLI、LSP 语言服务器、MCP 服务器、WASM 绑定四种形态发布，并提供 VS Code/JetBrains/Neovim/Zed 编辑器扩展与 GitHub Action。按维护优先级列出支持的工具层级，README 声明 Continue、Aider 等工具已不在主动支持范围。开发预检需要 Rust、Node.js、Python 3 与 Bash。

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

- 789 条规则校验 CLAUDE.md/SKILL.md/hooks/MCP 等 agent 配置文件
- 覆盖 Claude Code、Codex CLI、Cursor、Copilot、Kiro 等多种工具的配置格式
- 提供自动修复、编辑器扩展（VS Code/JetBrains/Neovim/Zed）与 GitHub Action
- 同时提供 CLI、LSP、MCP 服务器与 WASM 绑定

## 适用场景

- 提交前校验团队仓库中的 CLAUDE.md/AGENTS.md 是否符合规范
- CI 中通过 GitHub Action 拦截失效的 agent 配置
- 在编辑器内实时获得 agent 配置的诊断与修复建议

## 场景标签

 · 领域:开发者工具/配置校验

## 证据(README 行号)

> L18:  Catch broken agent configs before your AI tools silently ignore them. 789 rules across Claude Code, Codex CLI, Ope
> L140: - `agnix-core` - shared validation engine library
> L142: - `agnix-lsp` - language server binary

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 498 --> 537
    line [501, 503, 506, 508, 511, 512, 514, 513, 515, 516, 517, 518, 521, 522, 524, 527, 529, 531, 532, 534, 534]
```

2026-11-30 501 → 2026-12-29 534（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `11b497ed1ff3` · [字段定义](../../DATASET.md)*
