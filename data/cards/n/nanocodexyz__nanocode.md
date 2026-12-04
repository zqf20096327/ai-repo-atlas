# nanocodexyz/nanocode

⭐ 1,022 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/nanocodexyz/nanocode) · [官网](https://nanocode.xyz) · 个人维护

**面向开发者的嵌入式 agent SDK：一个运行时承载 Codex 与 Claude**

以 Rust 编写的 SDK 与 CLI（命令 nc），为 Codex 和 Claude 两套 harness 提供统一运行时，可在终端、服务器、Worker、浏览器标签页或应用中运行。核心机制包括：每次模型与工具调用均写入日志的持久化执行（进程退出后回合可续跑）、Code Mode（模型编写单一程序调用所有工具、仅结果进入上下文）、子 agent 会话派生。计费方式支持订阅、API key 或 Tempo 账户支付。提供 TypeScript（WebAssembly）、Swift、C 语言绑定仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化执行：模型与工具调用全量日志，进程死亡后回合可完成
- Code Mode：模型写一个程序调用所有工具，仅结果进入上下文
- 同一运行时覆盖 Codex 与 Claude harness
- 多语言绑定：TypeScript/WebAssembly、Swift、C

## 适用场景

- 在终端对工作区提问并执行代码级工具调用
- 将 agent 会话嵌入服务器、Worker 或应用
- 用子 agent 会话拆分并管理长任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: SDK for frontier embedded agents, in Rust. One runtime for the Codex and Claude harnesses, with their own prompts an
> L9: - **Durable.** Every model call and tool call is journaled, so a turn finishes after its process dies.
> L15: ## The CLI

## 星数曲线

```mermaid
xychart-beta
    title "nanocodexyz/nanocode 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 661 --> 1054
    line [693, 710, 716, 717, 719, 723, 727, 728, 730, 731, 749, 783, 808, 820, 837, 857, 890, 904, 913, 1009, 1018, 1022]
```

2026-11-10 693 → 2026-12-04 1,022（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `131be0d2ed09` · [字段定义](../../DATASET.md)*
