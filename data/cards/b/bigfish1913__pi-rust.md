# bigfish1913/pi-rust

⭐ 409 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**给开发者的 Rust 编码代理运行时与终端 CLI**

rpi 是用 Rust 编写的库优先编码代理运行时，附带基于其构建的终端代理。由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可复用运行时、终端 UI 和稳定插件 ABI；同一实现可作嵌入式 SDK 或独立 CLI 运行。项目始于 Pi TypeScript SDK 的 Rust 重实现，现已发展出自有插件 ABI 与执行基础设施。提供会话持久化（JSONL）、自定义 OpenAI/Anthropic 兼容网关配置、请求超时与模型兼容性标志等运行时能力。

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

- 11 个可组合 crate，共享插件 ABI，可嵌入 SDK 或独立 CLI
- 崩溃可恢复的持久会话：JSONL 存储，从最后提交帧恢复
- 支持自定义 OpenAI/Anthropic 兼容网关与 compat 标志（thinkingFormat 等）
- faux provider 支持离线确定性演示与测试，无需 API key

## 适用场景

- 在终端用编码代理读写项目代码、运行测试
- 在自己的 Rust 进程中嵌入代理循环
- 开发工具或 provider 插件扩展每个会话
- 通过自定义网关接入自选模型

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L23: rpi began as a Rust reimplementation of the Pi TypeScript SDK

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 259 --> 419
    line [272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406]
```

2026-11-17 272 → 2026-12-16 406（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `2d47967c13ba` · [字段定义](../../DATASET.md)*
