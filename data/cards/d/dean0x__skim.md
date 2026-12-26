# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**面向编码 agent 的上下文压缩 CLI：削减代码与命令输出 token**

Rust 编写的 CLI 工具，面向使用 Claude Code、Cursor、Copilot 等编码 agent 的开发者：基于 tree-sitter 的 AST 解析在 18 种语言上把代码压缩为结构/签名/类型等 6 种视图（0-95% 缩减），并对测试、构建、lint 与 git 输出做压缩，提供 token 预算级联自动选档。`skim init` 为多个 agent 安装 PreToolUse/PostToolUse 钩子以重写命令并压缩运行后输出，同时向 CLAUDE.md/AGENTS.md 等文件写入使用指引；失败运行、超长输出、管道与重定向等场景保持原样输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 种语言的 AST 解析与 6 种压缩模式，支持 token 预算级联自动选档
- PreToolUse 钩子重写 ls/gh/cargo test/git diff 等命令为 skim 等价形式
- PostToolUse 钩子压缩 pytest/eslint/mypy 等成功运行的输出
- skim init 支持 Claude Code/Codex/Gemini/Copilot/Cursor 等 agent 的指引写入与卸载

## 适用场景

- 把大型代码库压缩后放入单个 prompt，让 agent 回答架构级问题
- 压缩测试与构建输出，减少 agent 消耗的 token
- 为多种编码 agent 统一安装上下文优化钩子与使用指引

## 场景标签

 · 领域:开发者工具/LLM 上下文优化

## 证据(README 行号)

> L5: Other tools filter terminal noise. Skim understands your code. It parses ASTs across 18 languages, strips implementa
> L44: ## Features
> L53: ### Command Rewriting (`skim init`)

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-27 31 → 2026-12-26 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1388172b9166` · [字段定义](../../DATASET.md)*
