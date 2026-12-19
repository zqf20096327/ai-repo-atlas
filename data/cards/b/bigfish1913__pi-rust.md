# bigfish1913/pi-rust

⭐ 426 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**给开发者的 Rust 编码 agent 运行时与终端 CLI**

以 Rust 编写的 library-first 编码 agent 运行时，含 11 个可组合 crate：provider 适配层、可崩溃恢复的持久化 agent 循环、可复用 runtime、终端 UI 与稳定插件 ABI，同一实现可作为内嵌 SDK 或可执行 CLI 使用。会话以 JSONL 持久化并在崩溃后从最后提交帧恢复；支持 OpenAI 兼容与 Anthropic 兼容网关的自定义模型配置、兼容性 flag、请求/流式超时与诊断环境变量。安装途径覆盖预编译脚本、npm、crates.io、brew/scoop 与源码构建。项目起自对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现。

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

- 11 个可组合 crate，共享插件 ABI，可嵌入 SDK 或 CLI 运行
- JSONL 持久会话，崩溃后从最后提交帧恢复
- 支持 OpenAI/Anthropic 兼容网关与 per-model 兼容 flag
- 提供离线 faux provider，示例与测试无需 API key

## 适用场景

- 在终端里对项目代码进行 agent 式读写与提问
- 在自己的 Rust 进程内嵌 agent 循环开发应用
- 编写扩展工具/插件供所有 rpi 会话使用
- 通过自定义网关接入 OpenAI 兼容模型服务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 270 --> 440
    line [284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426]
```

2026-11-20 284 → 2026-12-19 426（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6ab9c1f5b7a7` · [字段定义](../../DATASET.md)*
