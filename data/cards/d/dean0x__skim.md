# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 agent 优化上下文的 CLI：压缩代码、测试与 git 输出以省 token**

用 Rust 编写的命令行工具，面向使用 AI 编码 agent 的开发者：基于 tree-sitter 对 18 种语言做 AST 解析，以 6 种变换模式剥离实现细节、保留结构签名；同时压缩测试、构建、lint、包管理器与 git 输出，并按 token 预算自动级联选择压缩强度。`skim init` 为 Claude Code、Codex、Cursor 等安装 PreToolUse/PostToolUse 钩子改写命令、在运行后压缩输出，并向多个 agent 的配置文件写入使用指引。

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

- 18 种语言的 AST 解析，6 种变换模式（15-95% 缩减）
- token 预算级联自动选择压缩强度
- 为 Claude Code/Codex/Cursor 等 10+ agent 安装钩子与使用指引
- 测试/构建/lint/git 输出的结构化压缩，带三层降级

## 适用场景

- 让编码 agent 在有限上下文窗口内理解整个代码库架构
- 压缩 cargo test/pytest 等命令输出，减少 agent 消耗的 token
- 查看 AST 感知的 git diff，只保留变更相关上下文

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L1: # Skim: The Most Intelligent Context Optimization Engine for Coding Agents
> L53: ### Command Rewriting (`skim init`)
> L76: `skim init` adds instructions for code reads and for when to use `skim search` or `rg`.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-13 31 → 2026-12-12 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `23666a597a22` · [字段定义](../../DATASET.md)*
