# yannelli/pi-rust

⭐ 137 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码代理 harness 的 Rust 移植，与上游 1:1 对齐**

将 TypeScript 版 pi 编码代理 harness 以 Rust 重写，目标是与上游 pi 完全对齐（1:1 parity）：相同的 `pi` 命令、相同的 `~/.pi/agent` 配置路径、逐字节一致的会话文件与 RPC/JSON 事件，可与上游共用一套配置。单个二进制内置多 provider 的 LLM 流式 API、调用工具的 agent 循环与编码代理 CLI。TypeScript 扩展、技能、提示模板与主题经内嵌 QuickJS 引擎（含 Node 内置模块）原样运行，无需 Node.js；也可切换到 Node 22+ 后端。每日 parity 工作流与差异清单公开，安装提供 shell/PowerShell 脚本、Homebrew 与源码构建。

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

- drop-in 替换：复用上游 pi 的配置、会话与 RPC 事件格式
- 扩展经内嵌 QuickJS 运行，覆盖 Node 内置模块，无需 Node.js
- 单一二进制包含 LLM 流式 API、agent 循环与 CLI
- 每日 parity 报告与逐条差异清单

## 适用场景

- 在保留现有 pi 配置与会话的前提下换用 Rust 实现
- 在无 Node.js 环境运行 pi 及其 TypeScript 扩展
- 为 Zed 等编辑器提供 ACP 模式代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity. "Upstream pi" means the origina
> L9: - Drop-in replacement: the same `pi` command reads your `~/.pi/agent` setup. Session files, settings keys, config pa
> L15: - A streaming API for large language models (LLMs) from many providers.
> L16: - An agent loop that calls tools.

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 140
    line [43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91, 96, 101, 104, 106, 121, 127, 132, 132]
```

2026-12-04 43 → 2027-01-02 132（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4d35affde81d` · [字段定义](../../DATASET.md)*
