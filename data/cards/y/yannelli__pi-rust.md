# yannelli/pi-rust

⭐ 104 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码智能体 CLI 的 Rust 1:1 移植版**

以 Rust 重写 TypeScript 版 pi 编码智能体工具链，声称与上游 pi 命令、配置路径、会话格式和 RPC/JSON 事件逐字节一致，可共用 ~/.pi/agent 下的同一套设置。单个二进制内含多提供商 LLM 流式 API、工具调用 agent 循环与 pi CLI；TypeScript 扩展在内嵌 QuickJS 引擎上原样运行，无需 Node.js，也可切换到 Node 22+ 后端。通过每日 parity 对比工作流跟踪与上游差异，文档列出有意的行为差异与 SDK 限制。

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

- 与上游 pi 共用配置、会话与 RPC/JSON 事件格式（1:1 parity）
- TypeScript 扩展在内嵌 QuickJS 上运行，无需 Node.js
- 单二进制含多提供商 LLM 流式 API、agent 循环与 CLI
- 每日 parity 对比并公开差异清单

## 适用场景

- 在 Rust 环境下运行 pi 编码智能体而不装 Node.js
- 与上游 pi 共用同一套配置与会话数据
- 为 Zed 等编辑器通过 ACP 模式提供智能体
- 开发可复用的 pi 原生/TypeScript 扩展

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 21 --> 111
    line [28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91, 96, 101, 104]
```

2026-11-28 28 → 2026-12-27 104（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e2d2c4f8bfb3` · [字段定义](../../DATASET.md)*
