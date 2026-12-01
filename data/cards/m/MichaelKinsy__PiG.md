# MichaelKinsy/PiG

⭐ 909 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/MichaelKinsy/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**面向开发者的终端编码 agent Pi 的 Go 单二进制移植版**

PiG 将终端编码 agent Pi（TypeScript 代码库）按行为契约移植为 Go 原生单二进制，无需 Node.js 运行本体；上游 Pi 1.7.0 为行为基准，配对一致性场景逐项核验。支持通过兼容运行时模块运行 Pi 的 TypeScript 扩展，并可用 Go/Rust/Python/Common Lisp 编写扩展；可将扩展、技能与提示打包为 Piglet 组成可分享或可独立构建的命名 agent。提供脚本、npm、go install、Nix、源码多种安装途径；预稳定 0.x 版本，Windows 支持为预览，无安全沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按上游 Pi 1.7.0 行为契约移植，带一致性测试与移植边界文档
- 单原生二进制，本体不需 Node.js；TypeScript 扩展经兼容运行时运行
- 多语言扩展 SDK（Go/Rust/Python/Common Lisp）与 Piglet 命名 agent 打包
- RPC 模式可经 Unix socket 提供多会话服务

## 适用场景

- 在终端中运行与上游 Pi 行为一致的编码 agent
- 在无 Node.js 的环境中部署 Go 原生二进制 agent
- 用 Go/Rust/Python 编写扩展并打包可分享的 Piglet agent
- 通过 RPC socket 在多会话/自动化场景中驱动 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary. The binary
> L116: PiG's current package scope covers Pi's agent, AI, coding-agent, and TUI
> L140: |`coding/`|Public coding-agent SDK, extension contracts, Package support, and Piglet support.|

## 星数曲线

```mermaid
xychart-beta
    title "MichaelKinsy/PiG 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 721 --> 926
    line [770, 775, 783, 787, 789, 738, 826, 837, 847, 853, 858, 865, 867, 874, 879, 883, 886, 888, 892, 893, 898, 899, 903, 907, 909, 909]
```

2026-10-29 770 → 2026-12-01 909（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7f728443edbc` · [字段定义](../../DATASET.md)*
