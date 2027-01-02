# yannelli/pi-rust

⭐ 132 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**面向开发者的 pi 编码代理 Rust 移植，与上游 1:1 对等**

pi-rust 是 pi 编码代理（TypeScript）的 Rust 移植，目标是 1:1 对等：读取相同的 ~/.pi/agent 配置，会话文件、设置键、RPC 与 JSON 事件与上游逐字节一致，可与上游共用同一套配置。单个二进制内置多提供商 LLM 流式 API、调用工具的 agent 循环和 pi CLI。TypeScript 扩展、技能、提示模板无需改动即可运行在嵌入的 QuickJS 引擎上，无需 Node.js；也可切换到 Node 22+ 后端。每日 Parity 工作流对比上游并更新报告。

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

- 单一二进制包含多提供商 LLM 流式 API、agent 工具循环与 pi CLI
- 扩展运行在嵌入 QuickJS 引擎上，无需 Node.js，可选 Node 22+ 后端
- 与上游 pi 会话/设置/RPC 逐字节对等，每日自动对比并更新 parity 报告
- 支持 MCP 服务器、ACP 模式（接入 Zed 等编辑器）与扩展市场

## 适用场景

- 在已有 pi 配置和扩展的基础上换用 Rust 实现而不迁移配置
- 在没有 Node.js 运行时的环境中运行 pi 编码代理
- 通过 ACP 模式在 Zed 等编辑器中接入代理
- 对比 pi-rust 与 Node 版 pi 的内存、CPU 与启动性能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: pi-rust is a drop-in Rust port of the pi coding agent harness, built for 1:1 parity. "Upstream pi" means the origina
> L13: One binary contains:
> L17: - The `pi` coding agent command-line interface (CLI).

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `455186cab869` · [字段定义](../../DATASET.md)*
