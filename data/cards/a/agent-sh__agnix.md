# agent-sh/agnix

⭐ 524 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/agent-sh/agnix) · 组织维护

**AI 编码助手配置的 linter 与 LSP：校验 CLAUDE.md 等文件**

面向 AI 编码助手工作流的配置校验工具：788 条规则校验 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 配置等文件，覆盖 Claude Code、Codex CLI、Cursor、Copilot 等多个工具，提供 CLI、LSP、MCP server 与 WebAssembly 绑定，带 auto-fix 与 GitHub Action、多 IDE 编辑器扩展。以 Rust crate 与 npm 包发布；贡献侧本地开发要求 Rust、Node.js、Python 3、Bash。工具分 S-D 维护层级，部分工具的校验仍在待实现状态。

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

- 788 条规则校验 CLAUDE.md、AGENTS.md、SKILL.md、hooks、MCP 配置
- 提供 CLI、LSP、MCP server 与 WASM 绑定（agnix-core/rules/cli/lsp/mcp/wasm 六个 crate）
- auto-fix 与 VS Code、JetBrains、Neovim、Zed 编辑器扩展
- GitHub Action 集成，支持 --fix 安全修复模式

## 适用场景

- 在提交前校验 Claude Code / Codex CLI 等助手的配置文件语法
- 在 VS Code 或 JetBrains 中编辑 agent 配置时获得实时诊断
- 在 CI 中通过 GitHub Action 检查 agent 配置是否被静默忽略

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L3:  Lint agent configurations before they break your workflow
> L18:  Catch broken agent configs before your AI tools silently ignore them. 788 rules across Claude Code, Codex CLI, Ope
> L142: - `agnix-lsp` - language server binary

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agnix 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 488 --> 527
    line [491, 493, 494, 497, 499, 500, 501, 503, 506, 508, 511, 512, 514, 513, 515, 516, 517, 518, 521, 522, 524, 524]
```

2026-11-20 491 → 2026-12-19 524（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0a5ae9d2de39` · [字段定义](../../DATASET.md)*
