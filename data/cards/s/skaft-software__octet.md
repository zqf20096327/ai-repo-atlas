# skaft-software/octet

⭐ 267 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/skaft-software/octet) · [官网](https://octet.skaft.org) · 个人维护

**终端里的 Rust 编码 agent：读写代码、跑测试，可用任意语言扩展**

octet 是运行于终端的原生编码 agent，单一 Rust 进程承载 agent 循环、会话、权限、持久化与 TUI，核心不依赖 Node/Python/Bun。它读取代码、编辑文件、运行测试并管理可恢复会话；可调用云端或本地模型，支持原生音频输入（依赖模型路由）与计算机操作。扩展以 JSON-RPC 2.0 子进程形式接入，提供 Python/TypeScript/Rust/C++ SDK，另以可选实验包 `octet-pi-compat` 兼容 Pi 扩展。发布经 CI 签名并附 checksum，Windows 为 preview。自述为 hobby project。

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

- 单一 Rust 进程实现 agent 循环/会话/权限/TUI，核心无需 Node/Python/Bun
- 扩展为 JSON-RPC 2.0 子进程，可用任意语言编写（含无 SDK 的 Perl 示例）
- 原生音频输入与 computer-use 集成（依赖模型能力）
- 发布附 Sigstore 签名、checksum 与可复现的基准证据包

## 适用场景

- 在终端中让 agent 读取代码、编辑文件并运行测试
- 用任意语言编写子进程扩展接入 agent 工具体系
- 在同一会话中让模型处理音频输入并调用工具
- 通过适配器运行已有的 Pi 扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: octet reads code, edits files, runs tests and manages sessions from your terminal. One native
> L28: It runs cloud or local models, keeps resumable sessions, and takes tools as subprocess
> L54: **It hears what it works on.** Native audio input, so a model can take a WAV of your sketch,

## 星数曲线

```mermaid
xychart-beta
    title "skaft-software/octet 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 233 --> 270
    line [236, 237, 238, 240, 244, 245, 246, 247, 248, 251, 255, 257, 258, 260, 261, 264, 266, 267, 267]
```

2026-11-19 236 → 2026-12-18 267（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c8e7722a3820` · [字段定义](../../DATASET.md)*
