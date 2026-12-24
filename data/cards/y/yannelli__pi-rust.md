# yannelli/pi-rust

⭐ 96 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码代理 harness 的 Rust 移植版，与上游 1:1 兼容**

用 Rust 重写的 pi 编码代理 harness，目标是与 TypeScript 版上游 pi 命令行为逐字节一致：读取同一 `~/.pi/agent` 配置，会话文件、设置键、RPC 与 JSON 事件格式兼容。单二进制内含多提供商 LLM 流式 API、工具调用 agent 循环和 `pi` CLI。扩展机制支持原 TypeScript 扩展在嵌入式 QuickJS 引擎上运行（含 Node 内置模块），无需 Node.js；也可切换到 Node 22+ 运行时。每日运行 parity 工作流对比与上游差异并生成报告。安装方式包括 shell 脚本、PowerShell、Homebrew 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与上游 pi 逐字节兼容：同一命令、同一配置、可共用一套设置
- TypeScript 扩展经嵌入式 QuickJS 直接运行，不依赖 Node.js（可切换 Node 运行时）
- 每日 parity 对比工作流并公开差异报告
- 单二进制集成多提供商 LLM 流式 API 与工具调用 agent 循环

## 适用场景

- 在 Rust 环境中运行与 pi 兼容的编码代理 CLI
- 复用已有 pi 配置、扩展、技能与提示模板
- 在无 Node.js 的机器上运行 pi 扩展生态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity with pi. In this file, "upstream
> L15: - A streaming API for large language models (LLMs) from many providers.
> L17: - The `pi` coding agent, which has a command-line interface (CLI).

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 98
    line [20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91]
```

2026-11-25 20 → 2026-12-24 91（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e88076c7940` · [字段定义](../../DATASET.md)*
