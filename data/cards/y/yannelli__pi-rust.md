# yannelli/pi-rust

⭐ 70 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yannelli/pi-rust) · [官网](https://pi-rust.com/) · 个人维护

**pi 编码代理的 Rust 1:1 移植，单二进制 CLI**

将 TypeScript 版 pi 编码代理移植为 Rust 的单二进制实现，声称与上游 1:1 对等：读取相同的 `~/.pi/agent` 配置，会话文件、设置键、RPC 与 JSON 事件逐字节一致，TypeScript 扩展、技能、提示模板可直接运行（内嵌 QuickJS，无需 Node.js）。包含多提供商 LLM 流式 API、工具调用 agent 循环与 CLI；每日运行对等性对比并发布报告，文档列出与上游的既定差异与 SDK 限制。安装提供脚本、Homebrew 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制包含多提供商流式 API、agent 工具循环与 pi CLI
- 读取上游 pi 相同配置，会话/设置/事件逐字节兼容
- TypeScript 扩展经内嵌 QuickJS 运行，无需 Node.js
- 每日对比上游 pi 并更新对等性报告

## 适用场景

- 在不用 Node.js 的环境运行 pi 编码代理
- 与上游 pi 共用同一套扩展、技能与会话配置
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a384c09daff5` · [字段定义](../../DATASET.md)*
