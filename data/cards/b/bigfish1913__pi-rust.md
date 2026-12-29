# bigfish1913/pi-rust

⭐ 460 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 库优先的 coding-agent 运行时与终端 CLI，可嵌入或独立运行**

库优先的 Rust coding-agent 运行时，附带基于其上的终端 agent：11 个可组合 crate 覆盖 provider 适配器、崩溃可恢复的 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI，同一实现可作嵌入式 SDK 或独立 `rpi` 命令使用。起源于 Pi TypeScript SDK 的 Rust 重写。会话以 JSONL 持久化并在崩溃后从最后提交帧恢复；支持 OpenAI/Anthropic 兼容网关的 models.json 配置与 per-model compat 标志；提供离线 faux provider 供无密钥演示与测试。内置 TUI 已宣布停止更新并将在未来版本移除。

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

- 11 个可组合 crate，库与 CLI 共享同一实现
- 会话 JSONL 持久化，崩溃后从最后提交帧恢复
- 支持 OpenAI/Anthropic 兼容网关与 per-model compat 标志
- 稳定插件 ABI，工具/provider 可扩展每个会话

## 适用场景

- 在终端以 TUI 或 console 方式对项目运行 coding agent
- 在自己的 Rust 进程中嵌入 agent 循环
- 编写加载进全局 rpi 的工具或 provider 插件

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
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 314 --> 473
    line [327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454, 456, 460, 460]
```

2026-11-30 327 → 2026-12-29 460（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4bf12220957a` · [字段定义](../../DATASET.md)*
