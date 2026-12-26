# yannelli/pi-rust

⭐ 101 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**面向 pi 编码代理用户的 Rust 单二进制移植，与上游 pi 保持 1:1 兼容**

pi 编码代理 harness 的 Rust 移植版，目标与上游 TypeScript 版 pi 达到 1:1 一致：同一 `pi` 命令、读取相同的 `~/.pi/agent` 配置，会话文件、设置键、RPC 与 JSON 事件逐字节匹配，可与上游共用一套设置。单二进制包含多提供商 LLM 流式 API、调用工具的 agent 循环与 CLI。TypeScript 扩展经内嵌 QuickJS 引擎直接运行，无需 Node.js（也可切到 Node 22+）。每日运行 parity 工作流对比上游并更新报告；文档列出与上游的差异及 SDK 限制。安装提供脚本、Homebrew 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制包含 LLM 流式 API、agent 工具循环与 `pi` CLI
- 内嵌 QuickJS 运行现有 TypeScript 扩展，无需 Node.js 运行时
- 与上游 pi 共享配置与会话文件（`~/.pi/agent`）
- 每日 parity 工作流对比上游并发布差异报告

## 适用场景

- 在无需 Node.js 的环境中运行 pi 编码代理
- 复用现有 pi 扩展、技能与主题而无需改动
- 用单个二进制部署 Rust 版编码代理 CLI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity with pi. In this file, "upstream
> L15: - A streaming API for large language models (LLMs) from many providers.
> L16: - An agent loop that calls tools.

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 108
    line [25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91, 96, 101]
```

2026-11-27 25 → 2026-12-26 101（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `126ff614c1be` · [字段定义](../../DATASET.md)*
