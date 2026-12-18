# bigfish1913/pi-rust

⭐ 422 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写的库优先编码 Agent 运行时与终端 CLI**

rpi 是以 Rust 编写的库优先 coding-agent 运行时，附基于其上的终端 Agent。由 11 个可组合 crate 组成，覆盖 provider 适配器、崩溃可恢复的持久 Agent 循环、可复用运行时、终端 UI 与稳定插件 ABI，同一代码可作为嵌入式 SDK 或可执行命令使用。提供脚本安装、npm、crates.io、Homebrew/Scoop 与源码等多种安装方式；会话以 JSONL 持久化并在崩溃后从最近提交帧恢复。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现，现已包含自有插件 ABI 与执行基础设施。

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

- 11 个可组合 crate，可作为嵌入式 SDK 或终端 CLI 运行
- 会话持久化为 JSONL，崩溃后从最近提交帧恢复
- 支持自定义 OpenAI/Anthropic 兼容网关的 models.json 配置
- 稳定的插件 ABI，工具/提供方一次构建即可加载到全局会话

## 适用场景

- 在项目目录中运行终端编码 Agent 完成读写与测试
- 在自己的进程中嵌入 Agent 构建自定义应用
- 开发扩展所有会话的工具或 provider 插件
- 通过 OpenAI 兼容网关接入自有模型服务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 268 --> 436
    line [282, 284, 287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422]
```

2026-11-19 282 → 2026-12-18 422（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2e54ca24c08a` · [字段定义](../../DATASET.md)*
