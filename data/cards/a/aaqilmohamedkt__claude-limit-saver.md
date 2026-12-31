# aaqilmohamedkt/claude-limit-saver

⭐ 5 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/aaqilmohamedkt/claude-limit-saver) · [官网](https://crates.io/crates/claude-limit-saver) · 个人维护

**面向 Claude 用户的本地 CLI：压缩提示词、估算 token、省用量限额**

Rust 编写的本地命令行工具，通过多条子命令帮助用户在 Claude 用量限额内发送更少 token：安全/激进两种模式压缩提示词与上下文、代码压缩、日志去重、JSON 紧凑化、diff-only 跟进、提示缓存结构化、token 预算跟踪与长对话摘要。完全本地运行，无账号、无 API key、无网络、无遥测。token 计数为估算值（约 4 字符/token），因 Claude 的分词器未公开，仅用于规划。零外部依赖，仅用 Rust std 实现；需 Rust stable 环境通过 cargo 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- safe/aggressive 双模式压缩：safe 模式代码逐字节保留，aggressive 模式额外压缩代码
- 内置 benchmark：示例集总节省 87.8% token（verbose prompt 83.9%、错误日志 98.2%）
- 本地运行，无账号、API key、网络与遥测，文本不出机器
- 模型感知预算跟踪（haiku/sonnet/opus），70%/90% 阈值警告

## 适用场景

- 发送长提示词前压缩以延长 Claude 用量限额
- 管道处理日志/代码后只把必要内容粘进 Claude 或 Claude Code
- 跟踪 token 预算窗口，避免任务中途撞限
- 将长对话转为摘要后开新会话而非重发全部历史

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Make your Claude usage limit last longer.** A fast, local Rust CLI that
> L15: No account. No API key. No network. No telemetry. Your text never leaves
> L19: cargo install claude-limit-saver

## 星数曲线

```mermaid
xychart-beta
    title "aaqilmohamedkt/claude-limit-saver 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6de6ac546e9a` · [字段定义](../../DATASET.md)*
