# arthjean/paneflow

⭐ 109 · Rust · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/arthjean/paneflow) · [官网](https://paneflow.dev) · 个人维护

**面向编码 agent 的原生终端复用器：并行运行与检视会话**

Rust 与 GPUI 编写的原生终端复用器，供人与其编码 agent 共同使用：按标签页与分格组织项目，在 Git worktree 中隔离任务，agent 以普通 CLI 进程在普通终端中运行并连接各自的模型提供方，提示词预填、提交需显式确认。提供 dock（diff 检视、文件编辑器、终端）、会话驻留的宿主进程、跨 agent 的 read/write/ask CLI 协作原语，以及 flow.toml 声明式编排。GPL-3.0-or-later，提供 Linux/macOS/Windows 原生构建包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 CLI agent 可用（Claude Code、Codex、Gemini、opencode 等）
- paneflow CLI 让 agent 读取、搜索、写入彼此面板，写入需人工配对授权
- flow.toml 声明式编排面板生成、依赖排序与就绪等待
- 会话驻留独立宿主进程，关闭应用后可重连

## 适用场景

- 并行运行多个编码 agent 并分面板检视各自输出
- 让一个 agent 直接读取另一个 agent 的面板避免手动复制粘贴
- 用脚本或 agent 批量编排面板与提示词流程
- 在一处审查 agent 的未提交改动并逐块回退

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Paneflow is a native terminal multiplexer for coding agents. Run agents in parallel, keep their sessions running wh
> L16: Paneflow runs locally: agents are ordinary CLI processes in ordinary terminals and connect to their own model provi

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/paneflow 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 99 --> 110
    line [100, 103, 105, 107, 108, 109, 109]
```

2026-11-23 100 → 2026-12-08 109（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `da1e471221e2` · [字段定义](../../DATASET.md)*
