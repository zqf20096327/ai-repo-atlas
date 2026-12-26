# bigfish1913/pi-rust

⭐ 454 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**给开发者的 Rust 编码 agent 运行时与终端 CLI**

以库为先的 Rust 编码 agent 运行时，附带终端 agent 与 TUI/Web/桌面界面；由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、可复用运行时与稳定插件 ABI，同一实现可作嵌入式 SDK 或独立 rpi 命令使用。项目始于对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重写，后加入自有插件 ABI。会话以 JSONL 持久化并支持崩溃后从最后提交帧恢复。安装提供预编译脚本、npm、crates.io、brew/scoop 等途径，要求 Rust 1.88+ 或 Node.js 20+ 视安装方式而定。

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

- 11 个 crate 组成的库优先架构，可作 SDK 嵌入或 CLI 运行
- 会话持久化为 JSONL，崩溃后从最后提交帧恢复
- 支持 OpenAI 兼容网关与 Anthropic 兼容网关的 models.json 配置
- 宿主模式下可在一个本地进程运行多个独立会话

## 适用场景

- 在终端里以编码 agent 读取、修改项目代码并运行工具
- 在自己的 Rust 进程内嵌入一个可定制 agent
- 开发插件或自定义 provider 扩展所有会话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L66: |A tool/provider that extends every session|`rpi-plugin-sdk`|`examples/plugin-stub`|

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 288 --> 469
    line [303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447, 450, 454]
```

2026-11-27 303 → 2026-12-26 454（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e163a0702039` · [字段定义](../../DATASET.md)*
