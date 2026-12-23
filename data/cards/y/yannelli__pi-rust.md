# yannelli/pi-rust

⭐ 88 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码 agent 工具链的 Rust 移植：同一命令与配置直接替换**

将 TypeScript 编写的 pi 编码 agent 工具链移植为 Rust，目标与上游 1:1 对齐：同一 `pi` 命令、读取相同的 `~/.pi/agent` 配置，会话文件、设置键与 RPC/JSON 事件字节级一致，TypeScript 扩展经内嵌 QuickJS 引擎原样运行，无需 Node.js。单二进制内含多提供商 LLM 流式 API、调用工具的 agent 循环与 CLI。每日与上游对比并更新 parity 报告，文档列出有意保留的差异及 SDK 限制（如子会话、模型运行时的缺口）。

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

- 单二进制提供多提供商 LLM 流式 API、agent 循环与 `pi` CLI
- 内嵌 QuickJS 运行 TypeScript 扩展，无需 Node.js（可切换 Node 22+ 后端）
- 与上游 pi 共享 `~/.pi/agent` 配置，会话/设置/RPC 字节级一致
- 每日 parity 工作流对比 pi-rust 与上游并发布报告

## 适用场景

- 在 Rust 环境下运行 pi 编码 agent 而不安装 Node.js
- 复用已有 pi 的会话、设置、扩展与 skills 配置
- 为 Zed 等编辑器以 ACP 模式接入编码 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity with pi. In this file, "upstream
> L15: - A streaming API for large language models (LLMs) from many providers.
> L17: - The `pi` coding agent, which has a command-line interface (CLI).

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 94
    line [19, 20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88]
```

2026-11-24 19 → 2026-12-23 88（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f530a0677ffe` · [字段定义](../../DATASET.md)*
