# skaft-software/octet

⭐ 261 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/skaft-software/octet) · [官网](https://octet.skaft.org) · 个人维护

**终端里的 Rust 原生编码 agent，用多语言扩展可扩展**

运行于终端的编码 agent：读取代码、编辑文件、运行测试并管理会话。核心是单个 Rust 进程，承载 agent 循环、会话持久化、权限控制、TUI 与资源限制，不依赖 Node/Python/Bun。扩展以独立子进程形式通过 JSON-RPC 2.0 接入，可用任意语言编写并提供 Python/TypeScript/Rust/C++ SDK；另提供原生音频输入、computer-use、MCP 等可选集成包。支持云端与本地模型、可恢复会话、带签名的可复现发布。Windows 平台为预览状态，Pi 扩展兼容为逐扩展的实验性适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Rust 核心进程承载 agent 循环、会话、权限与 TUI，无需 Node/Python 运行时
- 扩展为 JSON-RPC 2.0 子进程，任意语言可写，附 Python/TypeScript/Rust/C++/C SDK
- 原生音频输入与 computer-use 能力可在同一会话中使用
- 发布带签名与校验和，基准测试附带可复跑的证据包

## 适用场景

- 在终端中让 agent 读取、编辑代码并运行测试
- 用任意语言为自己的工具链编写 agent 扩展
- 在本地模型上运行终端编码 agent
- 在会话中直接以音频输入与模型协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast, native coding agent for your terminal.
> L23: octet reads code, edits files, runs tests and manages sessions from your terminal. One native
> L144: |`crates/octet-ai`|model clients and provider routing|

## 星数曲线

```mermaid
xychart-beta
    title "skaft-software/octet 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 286
    line [10, 168, 197, 206, 221, 225, 226, 229, 232, 236, 237, 238, 240, 244, 245, 246, 247, 248, 251, 255, 257, 258, 260, 261, 261]
```

2026-11-02 10 → 2026-12-07 261（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d5e54d5f29f7` · [字段定义](../../DATASET.md)*
