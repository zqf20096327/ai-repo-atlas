# bigfish1913/pi-rust

⭐ 361 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**给开发者的 Rust 编码 agent 运行时与终端 CLI**

以库为先的 Rust 编码 agent 运行时，附带基于其构建的终端 agent。由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可嵌入运行时、终端 UI 与稳定插件 ABI，同一实现可作为嵌入式 SDK、全局 CLI 或 cdylib 插件使用。项目最初是 Pi TypeScript SDK 的 Rust 重实现，现含自有 Rust-native 插件 ABI 与执行基础设施。会话以 JSONL 持久化并支持崩溃中断点恢复；模型接入支持 Anthropic、OpenAI 兼容网关与离线 faux provider。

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

- 库优先运行时：嵌入式 SDK、CLI、插件三种用法共享同一实现
- JSONL 会话持久化与崩溃中断点恢复（从最后提交帧续跑）
- 插件 ABI 使工具/provider 一次构建即可扩展所有会话
- 支持 Anthropic、OpenAI 兼容网关及离线确定性 faux provider

## 适用场景

- 在项目目录用终端 TUI 进行编码 agent 会话
- 在自有进程内通过 rpi-agent crate 嵌入 agent 循环
- 通过 models.json 接入自定义 OpenAI 兼容网关
- 开发可被全局 rpi 加载的工具或 provider 插件

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L301: |`rpi-ai`|Provider-agnostic message, streaming and tool-schema types; Anthropic + OpenAI-compatible + `faux` provi

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 236 --> 372
    line [247, 253, 258, 262, 266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361]
```

2026-11-10 247 → 2026-12-09 361（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `47c874561b2b` · [字段定义](../../DATASET.md)*
