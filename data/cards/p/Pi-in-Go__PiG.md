# Pi-in-Go/PiG

⭐ 1,014 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**终端编码 Agent Pi 的 Go 语言移植版，单二进制无需 Node.js**

PiG 将 TypeScript 编写的终端编码 Agent Pi 按行为对齐方式移植为 Go 单一原生二进制，以钉定的上游 Pi 1.12.0 版本为行为契约，提供配对的奇偶性测试场景与移植状态清单。支持 Node.js 22.13+ 的 TypeScript 扩展运行，并可用 Go/Rust/Python/Common Lisp 编写扩展，可将扩展、技能与提示打包为可分享的 Piglet 可执行文件。提供 RPC 模式在 Unix socket 上服务多会话。项目自述为 pre-stable 0.x，Windows 支持为预览状态，且非 Pi 官方发布。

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

- 单二进制运行，无需 Node.js，TypeScript 扩展经兼容运行时模块执行
- 支持 Go/Rust/Python/Common Lisp 多语言扩展 SDK
- Piglet 机制：将扩展、技能、提示打包为可独立分发的组合
- RPC 模式在 Unix socket 上每连接服务一个会话

## 适用场景

- 在终端中通过编码 Agent 完成代码修改任务
- 为 Pi 生态编写 Go/Rust/Python 扩展
- 通过 RPC socket 在同一实例上服务多个 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L57: > **Status:** PiG is a pre-stable 0.x release checked against Pi 1.12.0+8af3093b with paired parity scenarios (port

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 22 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 933 --> 1021
    line [940, 943, 949, 959, 962, 968, 969, 971, 973, 976, 978, 981, 988, 989, 991, 992, 996, 997, 996, 1004, 1014, 1014]
```

2026-12-07 940 → 2027-01-02 1,014（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2e56ecf0051b` · [字段定义](../../DATASET.md)*
