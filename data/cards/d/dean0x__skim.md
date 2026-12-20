# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 Agent 压缩代码与命令输出的上下文优化 CLI**

基于 Rust 的 CLI 工具，面向使用 LLM 编码 Agent 的开发者：通过 tree-sitter 解析 18 种语言的 AST，按 6 种模式（full 到 types）压缩代码，提供 60-90% 的 token 缩减；同时压缩测试/构建/lint/git 输出，按 token 预算自动选择压缩档位。`skim init` 安装 PreToolUse/PostToolUse hook，重写 cat/grep 等命令并压缩运行后输出，支持 Claude Code、Codex、Cursor 等 11 种 Agent 的指引文件注入。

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

- 18 种语言的 AST 解析与 6 级压缩模式（15-95% 缩减）
- skim init 安装 hook，重写 cat/grep/gh 等命令为 skim 等价调用
- 测试、构建、lint、包管理器与 git diff 输出的结构化压缩
- token 预算级联自动选择最激进的可用压缩档位

## 适用场景

- 把大型代码库压缩后放进单次 Agent 提示词
- 减少 Claude Code 等 Agent 消耗的测试与构建输出 token
- 为团队多种编码 Agent 统一注入代码阅读指引

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Skim: The Most Intelligent Context Optimization Engine for Coding Agents
> L65: ### After-Run Compression (Claude Code auto mode)
> L74: ### Agent Guidance (`skim init`)

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-20"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-21 31 → 2026-12-20 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `57739c900d47` · [字段定义](../../DATASET.md)*
