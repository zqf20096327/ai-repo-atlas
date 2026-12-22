# yannelli/pi-rust

⭐ 86 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**面向 pi 用户的 Rust 版编码代理，逐字节兼容原版**

将 TypeScript 编写的 pi 编码代理移植为 Rust 单二进制，定位为原版的 drop-in 替换：读取同一 `~/.pi/agent` 配置，会话文件、设置键、RPC/JSON 事件与上游逐字节一致。内置多提供商流式 LLM API、调用工具的 agent 循环与 `pi` CLI。TypeScript 扩展通过内嵌 QuickJS 引擎运行，无需 Node.js，也可切到 Node 22 后端。每日执行 parity 工作流比对差异并更新报告；文档列出与上游的已知差异，如扩展 SDK 在子会话与模型运行时方面的缺口。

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

- 与上游 pi 共享一套配置与会话文件，事件逐字节一致
- 内嵌 QuickJS 引擎运行 TypeScript 扩展，不依赖 Node.js
- 每日 parity 比对流程并公开差异报告
- 单二进制含多提供商流式 API、agent 循环与 CLI

## 适用场景

- 在 Rust 环境下运行与原版 pi 相同的编码代理工作流
- 复用现有 `~/.pi/agent` 配置、扩展与技能而无需迁移
- 为 Zed 等编辑器通过 ACP 模式接入代理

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
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 92
    line [19, 20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86]
```

2026-11-23 19 → 2026-12-22 86（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0ebd1a4f1a3b` · [字段定义](../../DATASET.md)*
