# vahmoh/Veda

⭐ 405 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**可用语音对话驱动的 Rust 从零编写的开源操作系统**

用 Rust 从零编写的开源操作系统，围绕内置 agent 构建：应用向 agent 声明可执行动作（100 余项），通过语音或文本下发指令，由 agent 在应用内执行。支持本地语言模型离线运行（听、想、说均不联网），也可配置 Anthropic 或 OpenAI API key。不可逆操作需用户确认。提供 USB 启动试用镜像、QEMU 虚拟机运行与源码构建三种方式，支持与 Windows/Linux 并存安装。硬件支持尚处早期，AMD 处理器支持在 main 分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 应用向 agent 声明 100 余项可执行动作，agent 执行与键鼠相同的代码路径
- 本地语言模型离线运行，语音数据不出本机
- 自研 bootloader、微内核、窗口系统与应用，非 Linux 发行版
- Desktop/Agentic 双模式，Super+A 切换

## 适用场景

- 通过语音让系统在应用中执行操作
- 本地离线环境使用语音助手
- 从源码构建并参与开发该操作系统

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: ### The Agentic-Native Operating System
> L17: An assistant bolted onto a system reads the screen and imitates a mouse. Veda was built around its agent.
> L20: - **It stays on your computer.** Veda can listen, think and speak without the Internet, and the sound of your voice

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 90 --> 433
    line [119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183, 186, 193, 211, 224, 256, 305, 378, 405]
```

2026-12-02 119 → 2026-12-31 405（+286）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f60877612da8` · [字段定义](../../DATASET.md)*
