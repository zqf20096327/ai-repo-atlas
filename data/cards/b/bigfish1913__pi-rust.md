# bigfish1913/pi-rust

⭐ 359 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**给开发者的 Rust 编码 Agent 运行时库与终端 CLI**

以库为主的 Rust 编码 Agent 运行时，附基于其构建的终端 Agent（rpi 命令）。由 11 个 crate 组成，覆盖 provider 适配器、可崩溃恢复的持久化 Agent 循环、可嵌入运行时、终端 UI 与插件 ABI；同一实现可作为内嵌 SDK、TUI 或 cdylib 插件使用。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重写，自带 Rust 原生插件 ABI 与执行基础设施。会话以 JSONL 持久化，支持崩溃后从最后提交帧恢复；提供离线 faux provider 供无 API key 的示例与测试。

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

- 11 个可组合 crate：provider 适配、agent 循环、运行时、TUI、插件 SDK
- JSONL 会话持久化，崩溃后从最后提交帧恢复
- 内置 Anthropic 与 OpenAI 兼容 provider，及离线 faux provider
- 同一实现以嵌入式 SDK、终端 CLI 或 cdylib 插件三种形态交付

## 适用场景

- 在自己进程内嵌入 Rust Agent（rpi-agent SDK）
- 在项目目录运行终端编码 Agent 做 README 阅读与命令执行
- 开发自有工具/Provider 并以插件形式扩展所有会话
- 通过 OpenAI 兼容网关接入自定义模型

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L303: |`rpi-agent`|The agent loop: `AgentTool`, events, hooks, queues, cancellation|

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 126 --> 380
    line [147, 228, 247, 253, 258, 262, 266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359]
```

2026-11-07 147 → 2026-12-07 359（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `78b24e1fc859` · [字段定义](../../DATASET.md)*
