# bigfish1913/pi-rust

⭐ 478 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的 coding-agent 运行时与终端 CLI，支持多模型接入**

由 11 个可组合 crate 构成的 Rust 库优先 agent 运行时，附终端 agent：覆盖 provider 适配器、崩溃后可恢复的持久 agent loop、可复用运行时、终端 UI 与稳定插件 ABI，同一实现可用作嵌入式 SDK 或直接运行的 rpi 命令。起始于 Pi TypeScript SDK 的 Rust 重实现。会话以 JSONL 持久化，支持 OpenAI/Anthropic 兼容网关自定义模型、超时与重试控制、stderr 诊断。提供二进制安装脚本、npm、cargo、Homebrew/Scoop 等安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个可组合 crate：provider 适配器、持久 agent loop、插件 ABI
- 同一实现可作嵌入式 SDK、终端 CLI 或 cdylib 插件
- 会话 JSONL 持久化，崩溃后从最后提交帧恢复
- 支持 openai-completions/openai-responses/anthropic-messages 三种协议及兼容性 flag

## 适用场景

- 在终端中运行 coding agent 读写代码与执行工具
- 在自己的 Rust 进程内嵌入一个 agent loop
- 开发扩展所有会话的工具或 provider 插件
- 通过 OpenAI 兼容网关接入自定义模型

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L19: agent built on top of it. Eleven composable crates span provider adapters, a
> L21: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 334 --> 490
    line [347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454, 456, 460, 471, 474, 477, 477]
```

2026-12-04 347 → 2027-01-02 477（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c77af0456564` · [字段定义](../../DATASET.md)*
