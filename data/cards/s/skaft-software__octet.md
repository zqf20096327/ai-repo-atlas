# skaft-software/octet

⭐ 267 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/skaft-software/octet) · [官网](https://octet.skaft.org) · 个人维护

**面向开发者的终端编码 Agent：读代码、改文件、跑测试**

以单一原生 Rust 进程实现 agent 循环、会话、权限、持久化、终端 UI 与资源限制的编码 agent，核心不依赖 Node/Python/Bun。支持云或本地模型、可恢复会话；工具以 JSON-RPC 2.0 子进程扩展形式接入，可用任意语言编写（含无 SDK 的示例）。提供原生音频输入与 computer-use 能力；Pi 扩展经可选的实验性适配器运行，兼容性逐个扩展而定。发布带签名与校验和，Windows 为 preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程 Rust 核心，无需 Node/Python/Bun 运行时
- 任意语言的 JSON-RPC 2.0 子进程扩展（Python/TypeScript/Rust/C++/无 SDK）
- 原生音频输入与 computer-use 集成
- 可复现发布：CI 签名、校验和、Sigstore 与证据包

## 适用场景

- 在终端里让 agent 读取代码、编辑文件并运行测试
- 用自己熟悉的语言为编码 agent 编写工具扩展
- 在低内存环境下运行轻量 agent 核心

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast, native coding agent for your terminal.
> L23: octet reads code, edits files, runs tests and manages sessions from your terminal. One native
> L27: It runs cloud or local models, keeps resumable sessions, and takes tools as subprocess

## 星数曲线

```mermaid
xychart-beta
    title "skaft-software/octet 星数(近 20 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 229 --> 270
    line [232, 236, 237, 238, 240, 244, 245, 246, 247, 248, 251, 255, 257, 258, 260, 261, 264, 266, 267, 267]
```

2026-11-16 232 → 2026-12-15 267（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f46f67ccc2f1` · [字段定义](../../DATASET.md)*
