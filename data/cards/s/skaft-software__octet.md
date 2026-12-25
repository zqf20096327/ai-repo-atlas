# skaft-software/octet

⭐ 267 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/skaft-software/octet) · [官网](https://octet.skaft.org) · 个人维护

**终端内的 Rust 编码 Agent，支持多语言扩展**

octet 是运行于终端的编码 agent：单进程 Rust 内核负责 agent 循环、会话、权限、持久化、终端 UI 与资源限制，核心不依赖 Node/Python/Bun。支持云端或本地模型、可恢复会话，工具以 JSON-RPC 2.0 子进程扩展接入，可用 Python/TypeScript/Rust/C++ 或无 SDK 编写。原生音频输入与计算机操控集成在同一会话中。另提供可选的 Pi 扩展兼容适配器（实验性）。安装方式含 shell 安装脚本、PowerShell 安装器、cargo install 与 npm launcher；Windows 为预览状态，音频能力依模型路由而定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程 Rust 内核，核心无需 Node/Python/Bun 运行时
- 扩展为 JSON-RPC 2.0 子进程，任意语言编写，带 OS 级权限
- 原生音频输入与计算机操控在同一会话中
- 可选安装的 Pi 扩展兼容适配器 octet-pi-compat

## 适用场景

- 在终端里读写代码、运行测试、管理编码会话
- 用任意语言为 agent 编写自定义工具扩展
- 复用已有 Pi 扩展（经实验性适配器）
- 让模型直接处理音频输入并调用工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast, native coding agent for your terminal.
> L24: octet reads code, edits files, runs tests and manages sessions from your terminal. One native
> L28: It runs cloud or local models, keeps resumable sessions, and takes tools as subprocess

## 星数曲线

```mermaid
xychart-beta
    title "skaft-software/octet 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 244 --> 270
    line [246, 247, 248, 251, 255, 257, 258, 260, 261, 264, 266, 267, 268, 267, 267]
```

2026-11-26 246 → 2026-12-25 267（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2d4d8314a508` · [字段定义](../../DATASET.md)*
