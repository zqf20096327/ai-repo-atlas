# bigfish1913/pi-rust

⭐ 394 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**为开发者提供 Rust 编写的编码代理运行时与终端 CLI**

以 Rust 编写的 library-first 编码代理运行时，附终端代理 CLI，由 11 个可组合的 crate 构成，覆盖 provider 适配器、可崩溃恢复的持久代理循环、可嵌入运行时、终端 UI 与稳定插件 ABI。同一实现可作嵌入式 SDK、终端命令或 cdylib 插件使用。会话以 JSONL 持久化并支持崩溃后从最后提交帧恢复；支持 OpenAI 兼容与 Anthropic 兼容网关的自定义模型配置及 compat 兼容标志。安装途径包括预编译脚本、npm、crates.io、brew/scoop 与源码构建。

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

- 11 个可组合 crate：provider 适配、持久代理循环、运行时、TUI、插件 ABI
- 会话持久化为 JSONL，崩溃后从最后提交帧恢复
- 支持自定义 OpenAI/Anthropic 兼容网关及 compat 兼容标志配置
- 内置离线 faux provider，SDK 示例无需 API key 与网络即可运行

## 适用场景

- 在终端对项目目录进行编码代理式读写操作
- 在自己的进程内嵌入代理循环构建自有 agent
- 开发插件或自定义 provider 扩展每次会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 256 --> 406
    line [268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394]
```

2026-11-15 268 → 2026-12-14 394（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `515a1033c798` · [字段定义](../../DATASET.md)*
