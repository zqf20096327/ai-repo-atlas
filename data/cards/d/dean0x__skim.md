# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 agent 压缩代码与命令上下文的 Rust CLI 工具**

用 tree-sitter 解析 18 种语言的 AST，将源码从完整实现压缩为结构/签名/类型等 6 档视图（宣称 15-95% 缩减），并提供命令重写（skim init 安装 PreToolUse/PostToolUse 钩子改写 ls/grep/git diff 等命令）、测试/构建/lint/包管理器输出的压缩提取、AST 感知的 git diff 渲染，以及按 token 预算自动选择压缩档位。通过 skim init 为 Claude Code、Codex、Gemini、Copilot、Cursor 等多个编码 agent 写入引导文件。面向使用编码 agent 的开发者。MIT 许可，以 crates.io/npm 分发。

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

- 18 种语言的 AST 解析与 6 档代码压缩模式
- PreToolUse 钩子自动重写 cat/grep/git diff 等命令
- 测试、构建、lint、git 输出的噪声剥离与要点提取
- Token 预算级联自动选择压缩档位

## 适用场景

- 把大型代码库压缩后塞进单次 prompt 让 agent 回答架构问题
- 压缩 cargo test/pytest/eslint 等输出减少 agent 消耗的 token
- 为 Claude Code/Cursor 等多个 agent 统一配置 skim 使用指引

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L1: # Skim: The Most Intelligent Context Optimization Engine for Coding Agents
> L3: > **Code skimming. Command rewriting. Test, build, and git output compression. Codebase heatmap. Token budget cascad
> L76: `skim init` adds instructions for code reads and for when to use `skim search` or `rg`.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-22 31 → 2026-12-21 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bd0ffcf4e69f` · [字段定义](../../DATASET.md)*
