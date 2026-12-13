# bigfish1913/pi-rust

⭐ 389 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**面向开发者的 Rust 编码 agent 运行时库与终端 CLI**

以 Rust 编写的库优先型编码 agent 运行时，附带基于其构建的终端 agent。由 11 个可组合的 crate 组成，覆盖 provider 适配器、可崩溃恢复的持久 agent 循环、可嵌入运行时、终端 UI 与插件 ABI，同一份代码可作嵌入式 SDK 或 rpi 命令使用。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重写，现含自有的插件 ABI。提供预编译二进制、npm、crates.io、brew/scoop 及源码安装路径，会话以 JSONL 持久化并支持崩溃后从最后提交帧恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 crate 组成的库优先架构，可作嵌入式 SDK 或终端 CLI
- 持久化 agent 循环：会话存为 JSONL，崩溃后从最后提交帧恢复
- 插件 ABI 允许以 cdylib 插件扩展工具与 provider
- 支持 OpenAI 兼容与 Anthropic 兼容网关的 models.json 配置

## 适用场景

- 在终端里让 agent 读取项目并执行代码任务
- 在自己的 Rust 进程内嵌入 agent（rpi-agent/rpi-ai/rpi-tools）
- 开发可被所有 rpi 会话加载的工具或 provider 插件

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
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 254 --> 401
    line [266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389]
```

2026-11-14 266 → 2026-12-13 389（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8f1e19ad9711` · [字段定义](../../DATASET.md)*
