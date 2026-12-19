# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 agent 压缩代码与命令输出的上下文优化 CLI**

用 Rust 编写的上下文优化 CLI：基于 tree-sitter 的 AST 解析覆盖 18 种语言，提供 6 种转换模式（结构/签名/类型等，缩减 15-95%）与 token 预算级联；`skim init` 为 Claude Code、Codex、Cursor 等 agent 安装 PreToolUse/PostToolUse 钩子，重写 `cat`、`grep`、测试与 lint 命令并压缩输出；另支持 git diff 的 AST 感知渲染。回退策略为结构化解析→正则→原样透传。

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

- 18 种语言的 AST 解析与 6 种精简模式（15-95% 缩减）
- token 预算级联自动选择适配预算的模式
- PreToolUse/PostToolUse 钩子重写并压缩命令输出
- git diff 的 AST 感知渲染与码量护栏

## 适用场景

- 把大型代码库压缩后放入单次 LLM 提问做架构问答
- 给 Claude Code 等 agent 安装钩子自动节省上下文 token
- 压缩测试、构建、lint 与包管理器输出中的噪声

## 场景标签

 · 领域:开发者工具/LLM 上下文优化

## 证据(README 行号)

> L16: **Context capacity is not the bottleneck. Attention is.** Every token you send to an LLM dilutes its focus. Researc
> L65: ### After-Run Compression (Claude Code auto mode)
> L76: `skim init` adds instructions for code reads and for when to use `skim search` or `rg`.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-20 31 → 2026-12-19 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `83d8bf694f3b` · [字段定义](../../DATASET.md)*
