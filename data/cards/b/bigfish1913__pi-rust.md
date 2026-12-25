# bigfish1913/pi-rust

⭐ 450 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**Rust 编写的 coding-agent 运行时与终端 CLI，供开发者构建/运行编程代理**

library-first 的 Rust coding-agent 运行时，由 11 个可组合 crate 组成：provider 适配层、可崩溃恢复的持久 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI；同一实现可作为嵌入式 SDK 或独立的 rpi CLI 使用。会话以 JSONL 持久化，进程崩溃后从最后提交帧恢复。支持通过 models.json 配置 OpenAI/Anthropic 兼容网关，并提供 faux 离线 provider 用于无密钥、无网络的确定性测试。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现。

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

- 11 个 crate 组成的 library-first 架构，可作嵌入式 SDK 或独立 CLI
- 会话持久化为 JSONL，崩溃后从最后提交帧恢复
- 通过 models.json 接入 OpenAI/Anthropic 兼容网关，含 compat 兼容性配置项
- faux 离线 provider 支持无 API key 的确定性 agent 循环测试

## 适用场景

- 在终端中以 TUI/console 方式运行 coding agent 处理项目任务
- 在自己的 Rust 进程中嵌入 agent 循环（rpi-agent/rpi-ai/rpi-tools）
- 以 cdylib 插件形式为所有 rpi 会话扩展工具与 provider
- 对接自建 OpenAI 兼容网关运行自定义模型

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 285 --> 465
    line [300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450]
```

2026-11-26 300 → 2026-12-25 450（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `389d5b2682ca` · [字段定义](../../DATASET.md)*
