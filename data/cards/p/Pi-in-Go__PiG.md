# Pi-in-Go/PiG

⭐ 959 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**Pi 编码代理的 Go 原生单二进制重实现，面向终端开发者**

PiG 是终端编码代理 Pi（TypeScript）的 Go 移植版，以行为对齐为约束：固定上游 Pi 1.8.0 作为行为基准，用配对一致性场景验证移植结果。单原生二进制运行，不依赖 Node.js，但 Pi 的 TypeScript 扩展可在 Node 22.13+ 兼容运行时上执行，另支持用 Go/Rust/Python/Common Lisp 编写扩展，并可将扩展、技能与提示打包为可分享或可编译的 Piglet 组合。0.x 预稳定阶段，Windows 支持为预览，无安全沙箱，需自行以容器或虚拟机隔离。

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

- 以 Pi 1.8.0 为行为基准，配对一致性场景验证移植范围
- 单原生二进制，无需 Node.js；TypeScript 扩展经兼容运行时仍可运行
- 扩展支持 Go/Rust/Python/Common Lisp 多语言 SDK
- Piglet 组合可将扩展、技能、提示打包为独立可执行代理

## 适用场景

- 在终端用原生二进制运行 Pi 兼容的编码代理
- 在无 Node.js 环境部署 Pi 生态的代理工作流
- 通过 Unix socket RPC 同时服务多个代理会话
- 用 Piglet 组装并分发定制编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary. The binary
> L21: PiG is a pre-stable 0.x release. Core paths are ported and checked against Pi 1.8.0 with paired parity scenarios; e
> L116: PiG's current package scope covers Pi's agent, AI, coding-agent, and TUI

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 939 --> 960
    line [940, 943, 949, 959]
```

2026-12-07 940 → 2026-12-12 959（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `56a34333a482` · [字段定义](../../DATASET.md)*
