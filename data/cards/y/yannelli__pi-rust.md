# yannelli/pi-rust

⭐ 70 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码 agent 的 Rust 移植版，实现与上游 1:1 对等**

将 TypeScript 版 pi 编码 agent 移植为 Rust 单二进制，包含多 provider 的流式 LLM API、工具调用 agent 循环与 pi CLI。复用上游的 ~/.pi/agent 配置，会话文件、设置键与 RPC/JSON 事件与上游逐字节一致；TypeScript 扩展、技能、提示模板在嵌入式 QuickJS 引擎上运行，无需 Node.js（也可切换到 Node 22+）。每日运行 Parity 工作流对比上游并发布差异报告，文档列出了 SDK 尚存的差异与限制。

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

- 单二进制提供 CLI、agent 循环与多 provider 流式 API
- 与上游 pi 共用一套配置与会话格式，可互换使用
- 扩展运行于嵌入式 QuickJS，无需 Node.js 运行时
- 每日 Parity 报告跟踪与上游的差异

## 适用场景

- 在终端用 pi 编码 agent 处理代码任务
- 在无 Node.js 环境运行 pi 及其 TypeScript 扩展
- 为 pi 编写或安装扩展并连接 MCP 服务器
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
    title "yannelli/pi-rust 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 75
    line [14, 15, 17, 19, 20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70]
```

2026-11-19 14 → 2026-12-18 70（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `948e3a2100b3` · [字段定义](../../DATASET.md)*
