# bigfish1913/pi-rust

⭐ 327 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的编码代理运行时与终端 CLI，可嵌入或插件扩展**

以库为先的 Rust 编码代理运行时，附带基于它构建的终端代理。由 11 个可组合 crate 组成，覆盖 provider 适配器、崩溃可恢复的持久化 agent loop、可嵌入 runtime、终端 UI 与稳定的插件 ABI，同一代码可作为内嵌 SDK 或独立 `rpi` 命令运行。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现，现包含自有插件 ABI。安装覆盖预编译脚本、npm、crates.io、brew/scoop 与源码；模型侧支持 Anthropic 与 OpenAI 兼容网关。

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

- 11 个单向依赖的 crate，可用作嵌入 SDK、CLI 或插件宿主
- JSONL 会话持久化，崩溃后从最后提交帧恢复
- 插件采用稳定 #[repr(C)] ABI 契约
- 提供无 API key、离线确定性的 faux provider 用于测试与演示

## 适用场景

- 在终端中运行编码代理读取项目并执行工具
- 在自己的进程内嵌入 agent loop 构建代理应用
- 开发可被所有会话加载的工具/provider 插件
- 对接 OpenAI 兼容网关运行自定义模型

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L294: |`rpi-ai`|Provider-agnostic message, streaming and tool-schema types; Anthropic + OpenAI-compatible + `faux` provi

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 129 --> 345
    line [172, 175, 176, 177, 179, 147, 228, 247, 253, 258, 262, 266, 268, 272, 278, 282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 327]
```

2026-10-29 172 → 2026-12-01 327（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `36b74d95c3cb` · [字段定义](../../DATASET.md)*
