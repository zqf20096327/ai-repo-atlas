# erkamyaman/sleepytoken

⭐ 2,593 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/erkamyaman/sleepytoken) · 个人维护

**夜间调度编码代理消耗剩余额度，把笔记想法变成项目**

一个 Rust 编写的 CLI 工具：读取你的 Claude/Codex/Gemini 等 agent 会话、Markdown/org 笔记、TODO 注释、GitHub issues 等想法来源，排序后由 agent 挑选当晚任务，把想法逐项整理成 SPEC.md 并交给多个编码 agent 并行实现；额度用尽的任务回队等待窗口重置后接力，早晨生成 REPORT.md。支持 brew/npm/cargo 安装与三平台预编译二进制，本地运行时对敏感信息做脱敏。需已登录的编码 agent， paid overage 关闭时无额外费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 11 种 agent 会话、笔记、issues 等想法来源并排序
- 多 agent 并行接力：额度耗尽自动等待窗口重置
- 按各 agent 的用量报告规划夜间预算（reserve_percent 等）
- 每个任务独立 git 仓库与检查点提交，早晨生成报告与 replay 回放

## 适用场景

- 睡觉前让闲置的订阅额度自动完成积压的想法和修复
- 从 Obsidian/org/Bear 笔记中批量消化未处理的 TODO
- 多个编码 agent 订阅并存时统筹调度用量

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: Your AI usage resets at 3am with 40% still unused. sleepytoken spends it. It reads your notes and agent sessions, pi
> L100: Every agent installed on your `PATH` takes part. Each one runs headless, in the task's folder:
> L114: Where a budget is readable, sleepytoken plans with it: an agent already at its limit waits for its

## 星数曲线

```mermaid
xychart-beta
    title "erkamyaman/sleepytoken 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 375 --> 2794
    line [576, 761, 969, 1098, 1246, 1665, 1882, 2116, 2204, 2266, 2323, 2445, 2519, 2593]
```

2026-12-10 576 → 2026-12-24 2,593（+2,017）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5f5e9d3e27d1` · [字段定义](../../DATASET.md)*
