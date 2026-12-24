# Pi-in-Go/PiG

⭐ 991 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Pi-in-Go/PiG) · [官网](https://pi-in-go.dev) · 个人维护

**用 Go 重写的终端编码 agent Pi，单二进制免 Node.js**

PiG 是对 TypeScript 编码 agent Pi 1.10.0 的 Go 移植，以行为对齐为契约（parity-bound），产出单个原生二进制。Pi 的 TypeScript 扩展经兼容运行时模块（需 Node.js 22.13+）运行，也可用 Go/Rust/Python/Common Lisp 编写扩展，并打包为可分享的 Piglet 可执行文件。提供 RPC 多会话服务模式（无鉴权，依赖 Unix socket 权限隔离）。当前为 pre-stable 0.x，Windows 支持为预览。非 Pi 官方发布。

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

- 单二进制运行，无需 Node.js（TypeScript 扩展除外）
- 多语言扩展 SDK：Go/Rust/Python/Common Lisp
- Piglet 可执行打包：捆绑扩展、技能与提示词
- RPC 模式按连接提供独立会话（PiG 0.8.0 新增）

## 适用场景

- 在终端中运行 Pi 兼容的编码 agent 而不依赖 Node.js 环境
- 用 Go/Rust/Python 编写 agent 扩展并打包成独立可执行 Piglet
- 通过 Unix socket 为多个客户端提供独立 RPC agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: PiG is Pi, the minimal and extensible coding agent for the terminal, rebuilt in Go as one native binary with no Nod
> L143: |`ai/`|Pi-compatible providers, model catalog, authentication, and streaming types.|
> L144: |`coding/`|Public coding-agent SDK, extension contracts, Package support, and Piglet support.|

## 星数曲线

```mermaid
xychart-beta
    title "Pi-in-Go/PiG 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 935 --> 996
    line [940, 943, 949, 959, 962, 968, 969, 971, 973, 976, 978, 981, 988, 989, 991]
```

2026-12-07 940 → 2026-12-24 991（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a652d5ecc565` · [字段定义](../../DATASET.md)*
