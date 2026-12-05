# bigfish1913/pi-rust

⭐ 355 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的 coding-agent 运行时与终端 CLI，供开发者嵌入或直接使用**

以库为先的 Rust 编码代理运行时，附带基于它构建的终端代理 rpi。由 11 个 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可嵌入运行时、终端 UI 与稳定插件 ABI，同一实现可作嵌入式 SDK、终端命令或 cdylib 插件使用。会话以 JSONL 持久化并支持崩溃后从最近提交帧恢复；提供 faux 确定性 provider 供离线测试。项目起始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现，自带 Rust 原生插件 ABI。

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

- 11 个单向依赖的 crate，共享同一实现供 CLI/SDK/插件三种用法
- JSONL 会话持久化，崩溃后从最近提交帧恢复而非重放
- faux provider 支持无 API key、无网络的确定性离线运行
- 提供安装脚本、npm 分发、Homebrew/Scoop 及 Windows PowerShell 安装器，均含 SHA-256 校验

## 适用场景

- 在项目目录中直接运行终端编码代理
- 在自己的进程中嵌入 agent 循环构建自定义代理
- 编写 tool/provider 插件扩展所有 rpi 会话
- 用 OpenAI 兼容网关接入自定义模型

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L23: rpi began as a Rust reimplementation of the Pi TypeScript SDK
> L301: |`rpi-ai`|Provider-agnostic message, streaming and tool-schema types; Anthropic + OpenAI-compatible + `faux` provi

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 127 --> 375
    line [179, 147, 228, 247, 253, 258, 262, 266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355]
```

2026-11-02 179 → 2026-12-05 355（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c5f738b85901` · [字段定义](../../DATASET.md)*
