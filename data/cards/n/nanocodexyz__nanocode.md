# nanocodexyz/nanocode

⭐ 1,038 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/nanocodexyz/nanocode) · [官网](https://nanocode.xyz) · 个人维护

**给嵌入 agent 开发者的 Rust SDK：统一运行 Codex/Claude harness**

以 Rust 编写的嵌入式 agent SDK，将 Codex 与 Claude 两类 harness 纳入同一运行时，各自保留原有 prompt 与工具，可运行于终端、服务器、Worker、浏览器标签页或应用内。核心机制：所有模型调用与工具调用写入日志实现 durable 会话（进程死亡后回合仍可完成）；Code Mode 由模型编写单个程序调用全部工具、仅结果进入上下文；子 agent 可派生独立 durable 会话；执行分发到笔记本、服务器或浏览器仅按需进行。CLI 与 SDK 双形态，另有 TypeScript/Swift/C 语言绑定。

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

- 统一运行 Codex 与 Claude harness 的单一 Rust 运行时
- 调用日志机制使回合在进程终止后仍可完成
- Code Mode：模型写程序调用工具，仅结果进入上下文
- TypeScript（WASM）/Swift/C 多语言绑定

## 适用场景

- 在 Worker 或浏览器标签页中嵌入 agent 会话
- 通过 ChatGPT/Claude 订阅或 API key 作为付费通道运行 agent
- 需要进程中断后可恢复的长时间 agent 任务
- 将 agent 运行时嵌入游戏引擎或应用（C 绑定）

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: SDK for frontier embedded agents, in Rust. One runtime for the Codex and Claude harnesses, with their own prompts an
> L9: - **Durable.** Every model call and tool call is journaled, so a turn finishes after its process dies.

## 星数曲线

```mermaid
xychart-beta
    title "nanocodexyz/nanocode 星数(近 23 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 692 --> 1069
    line [723, 727, 728, 730, 731, 749, 783, 808, 820, 837, 857, 890, 904, 913, 1009, 1018, 1022, 1023, 1024, 1025, 1029, 1035, 1038]
```

2026-11-15 723 → 2026-12-14 1,038（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `69f4228a4e29` · [字段定义](../../DATASET.md)*
