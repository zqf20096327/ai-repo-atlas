# bigfish1913/pi-rust

⭐ 426 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护

**面向开发者的 Rust 编码 agent 运行时与终端 CLI**

以 Rust 编写的 library-first 编码 agent 运行时，附终端 agent CLI，最初是对 Pi TypeScript SDK 的 Rust 重实现，后发展出自有的插件 ABI。由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的持久 agent 循环、运行时、终端 UI 与稳定插件 ABI，同一实现可作为嵌入式 SDK、cdylib 插件或 rpi 命令使用。会话以 JSONL 持久化并支持崩溃后从最后提交帧恢复；提供 Host 模式在单进程中运行多个持久 agent，支持终端 TUI/Console、Web 服务端与桌面预览三种界面。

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

- 11 个可组合 crate，覆盖 provider 适配、agent 循环、运行时与插件 ABI
- JSONL 会话持久化，崩溃后从最后提交帧恢复
- Host 模式单进程运行多个 agent，实测 1,000 个空闲 agent 占用约 58–61 MiB
- 支持 TUI、Console、Web 服务端与 GPUI 桌面预览多种界面

## 适用场景

- 在项目目录中运行终端编码 agent 完成读取、修改与测试
- 在自己的 Rust 进程中嵌入 agent（rpi-agent SDK）
- 编写工具或 provider 插件扩展所有会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L23: rpi began as a Rust reimplementation of the Pi TypeScript SDK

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `62c5101c71cc` · [字段定义](../../DATASET.md)*
