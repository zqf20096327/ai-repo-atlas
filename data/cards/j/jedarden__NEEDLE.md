# jedarden/NEEDLE

⭐ 33 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jedarden/NEEDLE) · [官网](https://jedarden.com/projects/needle/) · 个人维护

**headless 编码 agent 的任务队列编排器**

以 Rust 编写的 headless agent 编排器，从共享 bead 队列按确定性顺序取任务，经内置适配器派发给编码 CLI（Claude Code、OpenCode、Codex、Aider），并对每种执行结果定义显式处理路径（成功/失败/超时/崩溃/竞态/空队列）。多个 worker 通过 SQLite 原子认领无中心协调并行工作；默认启用 shipped-work 门与验证门。Linux x86_64 提供预编译二进制，其余平台需从源码编译，前置依赖 git、tmux 与 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性状态机驱动非确定性 agent，每种结果均有显式处理器
- SQLite 原子认领支持多 worker 并行，无中心编排器
- 内置 Claude Code/OpenCode/Codex/Aider 四种适配器
- shipped-work 门与按语言自动解析的验证门

## 适用场景

- 无人值守地批量处理编码任务队列
- 多 worker 并行消费同一工作区任务
- 对 agent 产出做提交推送与构建/测试验证门

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: NEEDLE is a wrapper for headless coding CLI agents. It processes a shared bead queue in deterministic order, dispat
> L160: NEEDLE is the missing middle: a **deterministic state machine that drives non-deterministic agents.** Every outcom

## 星数曲线

```mermaid
xychart-beta
    title "jedarden/NEEDLE 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-23", "2026-12-11"]
    y-axis "stars" 32 --> 35
    line [33, 34, 33, 33]
```

2026-11-12 33 → 2026-12-11 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f4e111b7357b` · [字段定义](../../DATASET.md)*
