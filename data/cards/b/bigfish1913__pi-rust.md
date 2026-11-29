# bigfish1913/pi-rust

⭐ 313 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的 coding-agent 运行时与终端 CLI，供开发者嵌入或直接使用**

rpi 是一个 library-first 的 Rust coding-agent 运行时，附带基于其上的终端 agent。由十一个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可嵌入运行时、终端 UI 与稳定插件 ABI，同一代码可作嵌入式 SDK 或可执行命令使用。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现，现含自有 Rust 插件 ABI。提供预编译二进制、npm、crates.io、Homebrew/Scoop 与源码安装；会话以 JSONL 持久化，崩溃后可从最后提交帧恢复。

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

- 十一个可组合 crate：provider 适配器、agent 循环、运行时、TUI、插件 ABI
- 会话以 JSONL 持久化，崩溃后从最后提交帧恢复而非重放
- 支持 OpenAI 兼容网关与 Anthropic 兼容网关的 models.json 配置
- 提供 faux 确定性 provider，SDK 示例离线运行、无需 API key

## 适用场景

- 作为终端 coding agent 在项目目录中交互使用
- 在自有进程内通过 rpi-agent 等 crate 嵌入构建 agent
- 以 cdylib 插件形式扩展全局 rpi 的工具或 provider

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
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 131 --> 329
    line [155, 167, 172, 175, 176, 177, 179, 147, 228, 247, 253, 258, 262, 266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313]
```

2026-10-27 155 → 2026-11-29 313（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `92943665cc08` · [字段定义](../../DATASET.md)*
