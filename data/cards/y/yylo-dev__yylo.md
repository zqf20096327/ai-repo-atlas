# yylo-dev/yylo

⭐ 70 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yylo-dev/yylo) · [官网](https://yylo.dev) · 个人维护

**面向开发者的多 AI 编码代理统一启动与会话管理 CLI**

单个静态 Rust 二进制（零外部依赖）构成的编码代理编排 CLI：通过 execve(2) 启动 pi、codex、agy 三类 harness，提供按终端 pane 的 O(1) 会话追踪与跨 harness 交接、@name 会话引用、零 token 的 Git 防护钩子（拦截敏感路径/密钥/强推）、工作树快照检查点与撤销、基于 merge-tree 的免检出合并校验、跨机器会话同步，以及 Git 式插件分发（yylo-ledger/yylo-flow 为可选伴侣插件）。要求 PATH 上至少安装一个 AI harness，Git >= 2.38。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Rust 二进制启动 pi/codex/agy 多 harness，无驻留包装进程
- 按终端 pane 的会话追踪、fork、跨 harness 交接（含 git 状态快照注入）
- 零 token Git 防护：pre-commit/pre-push 钩子拦截敏感路径、密钥泄露与强制推送
- 检查点/时间旅行撤销、免检出合并校验、可选 worktree 并行任务流（yylo-flow）

## 适用场景

- 在同一仓库的 pi/codex/agy 之间切换并延续会话上下文
- 给 AI 编码代理加 Git 钩子防止提交 .env、密钥或强推主分支
- 重构前打检查点，随时撤销代理对工作区的改动
- 多任务并行时在隔离 worktree 中运行代理并做确定性合并校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > Sub-1ms, **zero-dependency** native Rust multi-harness launcher, O(1) terminal-scoped session manager, zero-token 
> L7: - **Goal A — Sub-1ms Native Multi-Harness Launcher:** Single static Rust binary (zero external Cargo crates, zero Py
> L17: - **At least one AI harness on `$PATH`:**

## 星数曲线

```mermaid
xychart-beta
    title "yylo-dev/yylo 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-03 69 → 2027-01-02 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `399a4a080e49` · [字段定义](../../DATASET.md)*
