# herenfor/steward

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/herenfor/steward) · 个人维护 · 中文 README

**面向长程软件工程的最小因果快照编码微内核**

Steward 以固定的 6 个纯文本工具（read/edit/write/glob/grep/bash）暴露给模型，底层由静态 Rust 引擎与零依赖 Python 调度器实现 Bonsai 内容寻址快照、SQLite 因果 DAG、8 KiB 无损溢出日志、Split-Fold 世界线分叉合并、零历史盲审、投机竞赛与三树因果撤销。通过 ACP v1 服务器接入 Zed 等 ACP 客户端，或以 MCP/stdio 桥接形式嵌入 Claude Code、Codex 等外部 harness。预构建二进制覆盖 Linux/macOS，Windows 走 WSL2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定 6 工具表面 + Bonsai 快照与三树因果撤销
- Split-Fold 世界线分叉与投机竞赛（steward race）
- 零历史盲审 --review，自动触发修复 pass
- MCP + OAuth 2.1 与 ACP v1 stdio 服务器

## 适用场景

- 在长程多模块重构中隔离执行编码任务并保留因果审计
- 在 Zed 等 ACP 客户端中以本地 agent 形式运行
- 嵌入 Claude Code/Codex 等 harness 承接执行内核角色

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: > A minimal **Causal-Snapshot Coding Microkernel** for long-horizon software engineering.
> L9: **Steward** exposes **permanently only 6 plain-text tools** (`read`, `edit`, `write`, `glob`, `grep`, `bash`) to the
> L73: Run `steward connect` once to wire Steward into **Antigravity (`agy`)**, **Claude Code (`cc`)**, **Codex (`codex`)*

## 星数曲线

```mermaid
xychart-beta
    title "herenfor/steward 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `45470afeff45` · [字段定义](../../DATASET.md)*
