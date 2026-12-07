# agent-sh/agnix

⭐ 514 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**AI 编码助手配置的 linter 与 LSP：校验 agent 配置文件**

面向 AI 编码工具的配置校验器：提供 764 条规则，覆盖 Claude Code、Codex CLI、OpenCode、Cursor、Copilot 等十余个工具的 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 等配置文件，规则来源为官方规范与实测故障模式。通过 npm 或预编译二进制安装为 CLI，附带 VS Code/JetBrains/Neovim/Zed 编辑器扩展、GitHub Action，以及 Rust 实现的 LSP 与 MCP server 二进制。自带 --fix 自动修复模式与浏览器 playground。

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

- 764 条规则校验 CLAUDE.md/AGENTS.md/SKILL.md/hooks/MCP 等配置
- 支持 12+ 工具的分层维护（S 级：Claude Code、Codex CLI）
- 含 --fix 自动修复、LSP 语言服务器与 MCP server 二进制
- 提供 VS Code/JetBrains/Neovim/Zed 扩展与 GitHub Action

## 适用场景

- CI 中校验团队 agent 配置语法避免工具静默忽略
- 多工具（Cursor+Claude Code+Copilot）栈的配置一致性检查
- 开发 skill/插件时提前发现无效字段

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L18:  Catch broken agent configs before your AI tools silently ignore them. 764 rules across Claude Code, Codex CLI, Ope
> L40: agnix validates all of it - 764 rules sourced from official specs, academic research, and real-world breakage patte
> L142: - `agnix-lsp` - language server binary

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 452 --> 519
    line [457, 473, 477, 478, 479, 483, 484, 485, 487, 490, 491, 493, 494, 497, 499, 500, 501, 503, 506, 508, 511, 512, 514]
```

2026-11-07 457 → 2026-12-07 514（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `63a8589554c0` · [字段定义](../../DATASET.md)*
