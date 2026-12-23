# bigfish1913/pi-rust

⭐ 440 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**给开发者的 Rust 编码 agent 运行时与终端 CLI**

以 Rust 编写的 library-first 编码 agent 运行时，附带基于其构建的终端 agent；由十一个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的持久 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI，同一实现可作为嵌入式 SDK 或可直接运行的 `rpi` 命令使用。会话以 JSONL 持久化并在崩溃后从最近提交帧恢复；项目始于 Pi TypeScript SDK 的 Rust 重实现，并包含自己的 Rust 插件 ABI 与执行基础设施。提供预编译二进制、npm、crates.io、Homebrew/Scoop 及源码等多种安装途径。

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

- 十一个 crate 的单向依赖分层：provider 适配、agent 循环、运行时、TUI、插件 ABI
- 崩溃可恢复的持久会话（JSONL），从最近提交帧恢复
- 三种使用方式：终端编码 agent、进程内嵌入式 SDK、扩展所有会话的 cdylib 插件
- faux provider 支持无 API key、无网络的确定性离线运行与测试

## 适用场景

- 在终端里以 TUI 或 console 方式运行编码 agent 读写项目文件
- 在自己的 Rust 进程中嵌入一个可扩展工具与 provider 的 agent
- 开发编译为插件的工具或 provider，供所有 rpi 会话加载

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 282 --> 454
    line [296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440]
```

2026-11-24 296 → 2026-12-23 440（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ef659e02e3b4` · [字段定义](../../DATASET.md)*
