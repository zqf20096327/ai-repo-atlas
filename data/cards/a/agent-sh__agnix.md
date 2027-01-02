# agent-sh/agnix

⭐ 541 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**AI 编码助手配置的 linter 与 LSP：校验 CLAUDE.md/AGENTS.md 等文件**

面向 AI 编码工作流开发者提供配置校验：对 Claude Code、Codex CLI、Cursor、Copilot 等工具的配置文件（CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 配置等）运行 794 条规则检查，规则来源为官方规范、学术研究与实际故障模式；提供自动修复、CLI、LSP、MCP server、GitHub Action 及 VS Code/JetBrains/Neovim/Zed 编辑器插件。Rust 编写，npm 与预编译二进制分发；自 0.63.0 起 npm 包更名为 @avifen/agnix，未加 scope 的 agnix 包停留在 0.62.0。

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

- 794 条规则覆盖 13 类工具配置文件校验
- 提供自动修复与 safe-only 修复模式
- LSP 与 MCP server 二进制、GitHub Action 集成
- VS Code/JetBrains/Neovim/Zed 编辑器插件与浏览器 playground

## 适用场景

- 提交前校验仓库中 CLAUDE.md/SKILL.md 等配置语法
- 在多工具（Cursor+Claude Code+Copilot）栈中保持配置一致
- 在 CI 中用 GitHub Action 拦截损坏的 agent 配置

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L18:  Catch broken agent configs before your AI tools silently ignore them. 794 rules across Claude Code, Codex CLI, Ope
> L40: agnix validates all of it - 794 rules sourced from official specs, academic research, and real-world breakage patte
> L142: - `agnix-lsp` - language server binary

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 506 --> 539
    line [508, 511, 512, 514, 513, 515, 516, 517, 518, 521, 522, 524, 527, 529, 531, 532, 534, 536, 537, 537]
```

2026-12-04 508 → 2027-01-02 537（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f5b09046e982` · [字段定义](../../DATASET.md)*
