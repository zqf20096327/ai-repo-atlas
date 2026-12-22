# bigfish1913/pi-rust

⭐ 432 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**为开发者提供的 Rust 编码 agent 运行时与终端 CLI**

library-first 的 Rust 编码 agent 运行时，包含 11 个可组合 crate：provider 适配器、崩溃可恢复的持久 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI；同一实现可作为嵌入式 SDK 或独立 CLI 使用。起源于 Pi TypeScript SDK 的 Rust 重写，会话以 JSONL 持久化、崩溃后可从最后提交帧恢复，支持 OpenAI/Anthropic 兼容网关与 compat 标志。提供预编译二进制、npm、crates.io、brew/scoop 等安装途径。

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

- 11 个 crate 的 library-first 架构，同一代码可作 SDK、CLI 或插件
- JSONL 会话持久化，崩溃后从最后提交帧恢复
- 兼容 OpenAI/Anthropic 网关，支持 compat 标志（thinkingFormat 等）
- 插件 ABI：工具与 provider 可一次构建、全局加载

## 适用场景

- 在终端运行编码 agent 读写项目并执行测试
- 在自己的 Rust 进程内嵌入 agent 循环做二次开发
- 编写扩展所有会话的工具或 provider 插件

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L185: Sessions persist as JSONL and survive a crash mid-run; `rpi` resumes from the

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 283 --> 445
    line [296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432]
```

2026-11-23 296 → 2026-12-22 432（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bcb9df5b8f15` · [字段定义](../../DATASET.md)*
