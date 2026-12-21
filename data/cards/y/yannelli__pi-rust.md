# yannelli/pi-rust

⭐ 82 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码代理的 Rust 1:1 移植版，单二进制替代原版**

将 TypeScript 版 pi 编码代理移植为 Rust，命令仍为 `pi`，读取同一 `~/.pi/agent` 配置，会话文件、设置、RPC/JSON 事件与上游逐字节一致，可共用一套环境。单二进制内含多供应商 LLM 流式 API、工具调用 agent 循环与 CLI。TypeScript 扩展经内嵌 QuickJS 引擎运行（含 Node 内置模块），无需 Node.js，也可切换到 Node 22+。每日与上游做 parity 对比并发布报告，文档列出与上游的差异清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- drop-in 替代上游 pi：同一命令、同一配置目录、事件逐字节一致
- 内嵌 QuickJS 运行 TypeScript 扩展，无需 Node.js 运行时
- 单二进制包含多供应商 LLM 流式 API、agent 循环与 CLI
- 每日 parity 对比报告，文档逐条列出与上游的差异

## 适用场景

- 在 Rust 环境下运行 pi 编码代理而无需 Node.js
- 复用已有的 ~/.pi/agent 配置、扩展与会话
- 通过 ACP 模式接入 Zed 等编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity with pi. In this file, "upstream
> L15: - A streaming API for large language models (LLMs) from many providers.
> L17: - The `pi` coding agent, which has a command-line interface (CLI).

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 11 --> 88
    line [17, 19, 20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82]
```

2026-11-22 17 → 2026-12-21 82（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `02419f9d3d7e` · [字段定义](../../DATASET.md)*
