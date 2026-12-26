# bigfish1913/pi-rust

⭐ 456 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**面向开发者的 Rust 编码 Agent 运行时与终端 CLI**

由 11 个可组合 crate 构成的库优先编码 Agent 运行时，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI；同一实现可作为嵌入式 SDK 或独立 CLI 使用。会话以 JSONL 持久化并在崩溃后从最近提交帧恢复。项目起始于 Pi TypeScript SDK 的 Rust 重实现，后加入自有插件 ABI。提供预编译二进制、npm、crates.io、brew/scoop 及源码安装方式，支持自定义 OpenAI/Anthropic 兼容网关。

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

- 库优先架构：同一实现可作为嵌入式 SDK（rpi-agent）或 CLI（rpi-cli）运行
- 可崩溃恢复的持久 agent 会话（JSONL，从最近提交帧恢复）
- 稳定插件 ABI 与插件 SDK（cdylib 插件可被全局 rpi 加载）
- 支持 OpenAI/Anthropic 兼容网关与 models.json 模型配置

## 适用场景

- 在终端里运行编码 agent 处理项目任务
- 在自己的进程内嵌入一个 agent 运行时
- 开发可扩展到所有会话的工具或 provider 插件
- 通过自定义网关接入自有模型服务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L299: Eleven workspace crates, one shared version. Dependency direction is one-way

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 288 --> 469
    line [303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454]
```

2026-11-27 303 → 2026-12-26 454（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6c0515d207c6` · [字段定义](../../DATASET.md)*
