# bigfish1913/pi-rust

⭐ 474 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的编码 Agent 运行时与终端 CLI，供开发者嵌入或直接运行**

library-first 的 Rust 编码 Agent 运行时，由 11 个可组合 crate 构成，覆盖 provider 适配器、崩溃可恢复的持久化 Agent 循环、可复用运行时、终端 UI 与稳定插件 ABI，同一实现可作为嵌入式 SDK 或 `rpi` 命令使用。提供三种使用方式：直接运行终端编码 Agent、在自有进程中嵌入 Agent、通过 rpi-plugin-sdk 编写可被全局加载的扩展插件。会话以 JSONL 持久化并在崩溃后从最后提交帧恢复；支持 TUI、console、Web（rpi-web）与 GPUI 桌面预览。项目起始于 Pi TypeScript SDK 的 Rust 重实现。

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

- 11 个可组合 crate：provider 适配器、可恢复 Agent 循环、插件 ABI
- 会话以 JSONL 持久化，崩溃后从最后提交帧恢复
- 三种使用方式：终端 Agent、进程内嵌入 SDK、cdylib 插件
- 离线 faux provider 支持 demo 与测试，无需 API key

## 适用场景

- 在项目目录中运行终端编码 Agent 读取与修改代码
- 在自己的 Rust 进程中嵌入 Agent 循环与工具调用
- 编写工具/provider 插件扩展每个 rpi 会话
- 配置 OpenAI 兼容网关接入自有模型

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L21: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L24: rpi began as a Rust reimplementation of the Pi TypeScript SDK

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 319 --> 488
    line [333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454, 456, 460, 471, 474]
```

2026-12-02 333 → 2026-12-31 474（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72f03d753e9f` · [字段定义](../../DATASET.md)*
