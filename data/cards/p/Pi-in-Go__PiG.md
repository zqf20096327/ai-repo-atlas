# Pi-in-Go/PiG

⭐ 1,004 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**给开发者的终端编码 agent Pi 的 Go 原生二进制移植**

将 TypeScript 编写的 Pi 终端编码 agent 以 Go 重写为单一原生二进制，无需 Node.js 运行时；以 Pi 1.10.0 为行为契约，用配对一致性场景验证移植进度。支持通过兼容运行时运行 Pi 的 TypeScript 扩展，并可用 Go/Rust/Python/Common Lisp 编写扩展，将扩展、技能与提示打包为可分享的 Piglet 可执行文件；0.8.0 起提供 Unix socket RPC 多会话服务。Windows 支持为预览状态，未实现上游的远程 Session 与遥测/评测包。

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

- 以 Pi 1.10.0 为 pinned 行为参照，配对一致性场景验证移植
- TypeScript 扩展经兼容运行时可用，另支持 Go/Rust/Python/Common Lisp 扩展
- 扩展/技能/提示可打包为 Piglet 独立可执行文件
- RPC 模式在 Unix socket 上每连接提供一个会话（无鉴权，0600 权限）

## 适用场景

- 在终端以原生二进制运行 Pi 编码 agent，无需 Node.js 环境
- 用多语言编写扩展并打包成独立分发的 Piglet
- 通过 RPC socket 为多个客户端提供独立 agent 会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L66: Start PiG in the directory where you want it to work, run `/login` to connect a subscription or set your provider's

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 20 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 934 --> 1010
    line [940, 943, 949, 959, 962, 968, 969, 971, 973, 976, 978, 981, 988, 989, 991, 992, 996, 997, 996, 1004]
```

2026-12-07 940 → 2026-12-31 1,004（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `34ea599c19ef` · [字段定义](../../DATASET.md)*
