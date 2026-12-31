# yannelli/pi-rust

⭐ 127 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码代理的 Rust 一比一移植版，单二进制可直接替换**

用 Rust 重写的 pi 编码代理 harness，目标与上游 TypeScript 版逐字节对齐：同名 `pi` 命令、共用 `~/.pi/agent` 配置，会话文件、设置键与 RPC/JSON 事件与上游一致，并有每日对比更新的 parity 报告。单二进制内含多供应商 LLM 流式 API、调用工具的 agent 循环与 CLI。TypeScript 扩展、技能、提示模板经内嵌 QuickJS 引擎运行，无需 Node.js；也可切到 Node 22+ 后端。文档列出与上游的具体差异及 SDK 未支持项。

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

- 单二进制替代：读取同一 ~/.pi/agent 配置，会话与 RPC 事件逐字节对齐
- 扩展运行于内嵌 QuickJS，无需 Node.js；可切换 Node 22+ 后端
- 内置多供应商 LLM 流式 API 与工具调用 agent 循环
- 每日运行 parity 对比并发布差异报告

## 适用场景

- 想在无 Node.js 环境运行 pi 编码代理
- 复用现有 pi 的会话、设置与 TypeScript 扩展
- 通过 CLI 在终端使用编码代理并支持 MCP 服务器配置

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 136
    line [34, 42, 43, 44, 45, 47, 51, 52, 53, 55, 58, 59, 64, 67, 70, 76, 78, 82, 86, 88, 91, 96, 101, 104, 106, 121, 127]
```

2026-12-02 34 → 2026-12-31 127（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5bbd98f15cc1` · [字段定义](../../DATASET.md)*
