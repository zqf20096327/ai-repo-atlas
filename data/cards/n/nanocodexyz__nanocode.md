# nanocodexyz/nanocode

⭐ 1,025 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/nanocodexyz/nanocode) · [官网](https://nanocode.xyz) · 组织维护

**面向开发者的 Rust 嵌入式 Agent SDK，统一运行 Codex 与 Claude**

以 Rust 编写的嵌入式 agent SDK 与 CLI（命令 nc），将 Codex 与 Claude 两类 harness 统一到一个运行时，可在终端、服务器、Worker、浏览器标签页或应用中运行。机制上：每次模型与工具调用均写入日志，进程终止后回合可续完；Code Mode 由模型写一个程序调用全部工具，仅结果进入上下文；支持子 agent 会话与跨机配对（hands）。计费支持 ChatGPT/Claude 订阅、API key 或 Tempo 账户的 Machine Payments。提供 TypeScript/Swift/C 绑定仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一运行时同时承载 Codex 与 Claude harness（各自的提示词与工具）
- 每次模型与工具调用记录日志，进程死亡后回合可继续（durable）
- Code Mode：模型写单个程序调用所有工具，仅结果进入上下文
- 多语言绑定：TypeScript（WASM）、Swift（macOS/iOS）、C

## 适用场景

- 在终端或服务器中运行可中断恢复的编码 agent 会话
- 在浏览器标签页或应用内嵌入 agent 运行时
- 通过 hands 将会话的执行单元派发到本机或远端机器

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: SDK for frontier embedded agents, in Rust. One runtime for the Codex and Claude harnesses, with their own prompts an

## 星数曲线

```mermaid
xychart-beta
    title "nanocodexyz/nanocode 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 686 --> 1055
    line [716, 717, 719, 723, 727, 728, 730, 731, 749, 783, 808, 820, 837, 857, 890, 904, 913, 1009, 1018, 1022, 1023, 1024, 1025, 1025]
```

2026-11-12 716 → 2026-12-11 1,025（+309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `174cbd7b2301` · [字段定义](../../DATASET.md)*
