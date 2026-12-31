# bigfish1913/pi-rust

⭐ 474 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的编码 agent 运行时库与终端 CLI，可嵌入或直接运行**

rpi 是一个 Rust 实现的 library-first 编码 agent 运行时，附带基于其上的终端 agent。由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可复用运行时、终端 UI 与稳定插件 ABI；同一实现可作嵌入式 SDK 或独立 rpi 命令使用。项目起自对 Pi TypeScript SDK 的 Rust 重实现，提供 Web 服务器模式、宿主进程模式与 JSONL 持久会话（崩溃后从最近提交帧恢复）。安装途径含预编译脚本、npm、crates.io、Homebrew/Scoop 及源码构建。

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

- 11 个 crate 组成的库优先架构，含稳定插件 ABI，可作嵌入式 SDK 或 CLI
- JSONL 持久会话，崩溃后从最近提交帧恢复，非重放整轮
- 支持 OpenAI 兼容网关与 Anthropic 兼容网关，models.json 自定义 provider
- 离线 faux provider 支持无 API key、无网络的确定性 agent 循环测试

## 适用场景

- 在终端中运行编码 agent 读取项目、执行读写工具调用
- 在自己的 Rust 进程内嵌入 agent 循环与工具
- 编写插件或自定义 provider 扩展每个 rpi 会话
- 通过自定义网关接入自有模型端点

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L21: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L284: Build an agent against a deterministic in-process provider — no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 319 --> 488
    line [333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454, 456, 460, 471, 474]
```

2026-12-02 333 → 2026-12-31 474（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e40741b1d04a` · [字段定义](../../DATASET.md)*
