# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 Agent 优化上下文的 CLI：压缩代码与命令输出**

用 Rust 编写的上下文优化工具：基于 tree-sitter 对 17+ 种语言做 AST 解析，按 6 种模式剥离实现细节、保留结构签名；并对测试、构建、lint、包管理器与 git 输出做压缩，提供 token 预算级联与命令重写。通过 skim init 为 Claude Code、Codex、Cursor 等 Agent 安装 hook 与指导文件。以 crates.io 与 npm 包分发，MIT 许可。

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

- AST 解析支持 18 种语言，6 种转换模式（0-95% 缩减）
- skim init 安装 PreToolUse/PostToolUse hook，自动重写与压缩命令输出
- 测试、构建、lint、包管理器输出压缩，失败时回退为原始输出
- token 预算级联自动选择适配预算的最激进模式

## 适用场景

- 把大型代码库压缩后放入单次 prompt 让 Agent 理解架构
- 压缩 cargo test/pytest/tsc 等命令的冗长输出
- 为 Claude Code/Codex/Cursor 等 Agent 自动配置上下文节省规则

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Skim: The Most Intelligent Context Optimization Engine for Coding Agents
> L5: Other tools filter terminal noise. Skim understands your code. It parses ASTs across 18 languages, strips implementa
> L53: ### Command Rewriting (`skim init`)

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-25 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bab5cff61667` · [字段定义](../../DATASET.md)*
