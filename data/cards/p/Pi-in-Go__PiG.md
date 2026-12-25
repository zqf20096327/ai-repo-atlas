# Pi-in-Go/PiG

⭐ 992 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**面向终端开发者的 Go 版 Pi 编码 agent 单一二进制**

PiG 是 Pi（TypeScript 编写的终端编码 agent）的 Go 移植，以行为对齐为约束：上游 Pi 1.10.0 作为行为契约，通过成对一致性场景验证可观察行为。单二进制运行无需 Node.js；TypeScript 扩展经兼容运行时模块运行，另支持 Go/Rust/Python/Common Lisp 编写扩展，可打包为 Piglet 可执行组合。提供 RPC 模式在 Unix socket 上服务多会话（无鉴权，依赖文件权限）。当前为 0.x 预稳定版，Windows 支持为预览状态，未移植上游实验性远程会话与评测包。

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

- 单原生二进制，无需 Node.js 运行
- 扩展 API 与 Pi 对齐，支持 Go/Rust/Python/Common Lisp 扩展
- Piglet 机制可将扩展、技能与提示打包为独立可执行
- RPC 模式在 Unix socket 上提供多会话服务

## 适用场景

- 在终端中以编码 agent 辅助代码工作
- 为不同 agent 组合构建可分发的 Piglet 可执行
- 通过 RPC socket 让多个进程各自驱动独立会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L66: Start PiG in the directory where you want it to work, run `/login` to connect a subscription or set your provider's
> L91: Pi is the reference implementation. PiG follows Pi's behavior and design unless a Go constraint or an approved prod

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 935 --> 997
    line [940, 943, 949, 959, 962, 968, 969, 971, 973, 976, 978, 981, 988, 989, 991, 992]
```

2026-12-07 940 → 2026-12-25 992（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `64cb5705c661` · [字段定义](../../DATASET.md)*
