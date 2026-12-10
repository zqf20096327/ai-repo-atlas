# Pi-in-Go/PiG

⭐ 949 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**Pi 终端编码代理的 Go 原生单二进制移植版**

PiG 将上游 TypeScript 编码代理 Pi（pin 1.8.0）按行为契约翻译为 Go 单二进制，运行无需 Node.js；Pi 的 TypeScript 扩展通过兼容运行时模块执行，另支持用 Go/Rust/Python/Common Lisp 编写扩展，并可将扩展、技能与提示打包为 Piglet 生成独立可执行 agent。提供 RPC 模式以 Unix socket 多会话服务。当前为 0.x 预稳定版本，核心路径经成对 parity 场景核验，边缘用例仍在加固；Windows 支持为预览；不提供安全沙箱。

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

- 以 Pi 1.8.0 为行为契约的 parity 移植，附覆盖报告与上游同步台账
- 单二进制运行，无需 Node.js；TS 扩展经兼容运行时执行
- 扩展支持 Go、Rust、Python、Common Lisp，可打包为 Piglet 共享或构建为独立可执行
- RPC 模式（--mode rpc --listen）在 Unix socket 上提供多会话服务

## 适用场景

- 在无 Node.js 环境的终端中使用 Pi 兼容的编码代理
- 为多个客户端通过 Unix socket 提供 agent RPC 会话
- 用多种语言编写扩展并打包为可分发的定制 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary. The binary
> L86: Pi is the reference implementation. PiG follows Pi's behavior and design unless a Go constraint or an approved prod

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 939 --> 950
    line [940, 943, 949]
```

2026-12-07 940 → 2026-12-10 949（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `edd3794a43fd` · [字段定义](../../DATASET.md)*
