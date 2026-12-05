# skaft-software/octet

⭐ 260 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/skaft-software/octet) · [官网](https://octet.skaft.org) · 个人维护

**终端里的 Rust 编码 agent，支持任意语言扩展与多模态输入**

octet 是一个运行在终端的编码 agent：单个原生 Rust 进程负责 agent 循环、会话、权限、持久化、TUI 与资源限制，核心不依赖 Node/Python/Bun。它读取代码、编辑文件、运行测试、管理会话，可运行云端或本地模型；扩展以子进程形式通过 JSON-RPC 2.0 接入，可用任意语言编写。支持原生音频输入与电脑操作，Pi 扩展通过可选的实验性适配器 octet-pi-compat 运行（需 Node 22.19+，逐扩展兼容）。提供 macOS/Linux 安装脚本，Windows 为 preview。作者声明这是 hobby project。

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

- 原生 Rust 核心，无需 Node/Python/Bun 运行时
- 任意语言编写的 JSON-RPC 2.0 子进程扩展（含无 SDK 的 Perl 示例）
- 原生音频输入，模型可在同一上下文中处理 WAV 并调用工具
- 发布带签名、校验和与 Sigstore bundle，基准测试附带可复现证据包

## 适用场景

- 在终端中让 agent 读取代码、编辑文件并运行测试
- 用任意语言为编码 agent 编写自定义工具扩展
- 在对话中同时处理音频输入与代码任务

## 场景标签

`编码 Agent` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L24: octet reads code, edits files, runs tests and manages sessions from your terminal. One native
> L29: extensions you can write in any language that speaks JSON-RPC. It can also **listen to audio**
> L145: |`crates/octet-ai`|model clients and provider routing|

## 星数曲线

```mermaid
xychart-beta
    title "skaft-software/octet 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 285
    line [10, 168, 197, 206, 221, 225, 226, 229, 232, 236, 237, 238, 240, 244, 245, 246, 247, 248, 251, 255, 257, 258, 260]
```

2026-10-31 10 → 2026-12-05 260（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04a75321fd8f` · [字段定义](../../DATASET.md)*
