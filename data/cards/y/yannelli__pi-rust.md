# yannelli/pi-rust

⭐ 91 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码 Agent 的 Rust 移植，与上游 1:1 兼容**

用 Rust 重写的 pi 编码 agent harness，目标与 TypeScript 上游逐字节兼容：读取相同的 ~/.pi/agent 配置，会话文件、设置键与 RPC/JSON 事件保持一致，可作为同一套 setup 的替代二进制。单二进制内含多 provider 流式 LLM API、调用工具的 agent 循环和 pi CLI。TypeScript 扩展、skills、提示模板经内嵌 QuickJS 引擎运行，无需 Node.js；也可切换到 Node 22+ 后端。每日执行 Parity 工作流比对并发布差异报告，文档列出与上游的既定差异及 SDK 限制。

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

- 与上游 pi 会话、设置、RPC/JSON 事件逐字节兼容，共享同一 setup
- 内嵌 QuickJS 引擎运行 TypeScript 扩展，无需 Node.js（可选 Node 22+ 后端）
- 单二进制包含多 provider 流式 API、agent 工具循环与 CLI
- 每日 Parity 工作流比对上游并发布差异报告

## 适用场景

- 不想依赖 Node.js 运行 pi 编码 agent 及其扩展生态
- 在 Rust 环境下保持与现有 pi 配置、会话和扩展无缝衔接
- 通过 ACP 模式接入 Zed 等编辑器使用编码 agent
- 需要自定义 provider 与模型接入的 CLI 编码助手用户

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 98
    line [20, 24, 25, 28, 29, 32, 34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91]
```

2026-11-25 20 → 2026-12-24 91（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a27d19147c8e` · [字段定义](../../DATASET.md)*
