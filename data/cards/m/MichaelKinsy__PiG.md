# MichaelKinsy/PiG

⭐ 907 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/MichaelKinsy/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**终端编程 Agent Pi 的 Go 原生单二进制移植版**

PiG 将上游 TypeScript 实现的 Pi 终端编程 Agent 以行为对齐方式移植为 Go 原生二进制，运行不依赖 Node.js（TypeScript 扩展除外）；以固定锚定的 Pi 1.7.0 为行为基准，用配对场景检验移植一致性，并以 parity 文档记录差异。扩展可用 Go/Rust/Python/Common Lisp 编写，可将扩展、技能与提示打包为 Piglet 成独立可执行 Agent。当前为 0.x 预稳定版，Windows 支持为预览，且不提供模型输出沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单文件原生二进制，运行无需 Node.js
- 以 Pi 1.7.0 为行为基准的配对 parity 验证
- 多语言扩展 SDK 与 Piglet 可分享 Agent 组合
- RPC 模式可在 Unix socket 上服务多会话

## 适用场景

- 在终端运行编程 Agent 而不安装 Node.js 环境
- 基于 Go SDK 编写或嵌入自定义 Agent 扩展
- 打包专属工具集为可分发的独立 Agent 可执行文件
- 通过 RPC socket 同时服务多个 Agent 会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary. The binary
> L116: PiG's current package scope covers Pi's agent, AI, coding-agent, and TUI
> L181: PiG runs with the permissions of the user who starts it. PiG does not provide a security sandbox for model output,

## 星数曲线

```mermaid
xychart-beta
    title "MichaelKinsy/PiG 星数(近 26 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 722 --> 923
    line [751, 763, 770, 775, 783, 787, 789, 738, 826, 837, 847, 853, 858, 865, 867, 874, 879, 883, 886, 888, 892, 893, 898, 899, 903, 907]
```

2026-10-27 751 → 2026-11-29 907（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `03380d460c89` · [字段定义](../../DATASET.md)*
