# yannelli/pi-rust

⭐ 106 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码智能体 CLI 的 Rust 1:1 移植，单二进制运行**

将 TypeScript 编写的 pi 编码智能体工具移植为 Rust 实现，声称与上游 1:1 对等：复用同一个 `pi` 命令与 `~/.pi/agent` 配置，会话文件、设置键、RPC/JSON 事件与上游字节一致，并有每日 Parity 对比流程。单二进制内含多提供商 LLM 流式 API、调用工具的 agent 循环和 CLI。TypeScript 扩展、技能、提示模板经内嵌 QuickJS 引擎运行，无需 Node.js（也可切到 Node 22+）。文档列出与上游的差异清单及 SDK 尚存的缺口（子会话、资源加载、模型运行时）。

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

- 与上游 pi 共用同一配置目录与会话格式，可互换使用
- 内嵌 QuickJS 运行 TypeScript 扩展，不依赖 Node.js
- 单二进制包含多提供商 LLM 流式 API、agent 循环与 CLI
- 支持 MCP 服务器配置与扩展市场

## 适用场景

- 在终端以 CLI 方式运行 pi 编码智能体
- 不装 Node.js 环境运行现有的 pi TypeScript 扩展
- 在 Zed 等编辑器中通过 ACP 模式接入

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity with pi. In this file, "upstream
> L13: One binary has these parts:
> L16: - An agent loop that calls tools.

## 星数曲线

```mermaid
xychart-beta
    title "yannelli/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 25 --> 113
    line [32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91, 96, 101, 104, 106, 106]
```

2026-11-30 32 → 2026-12-29 106（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a511d19d298f` · [字段定义](../../DATASET.md)*
