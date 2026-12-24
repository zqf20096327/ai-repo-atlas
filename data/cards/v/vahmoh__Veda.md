# vahmoh/Veda

⭐ 211 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**Rust 编写的桌面操作系统：内置可对话操作系统的 AI agent**

以 Rust 从 UEFI 引导、微内核到窗口系统与应用全部自写的操作系统，可在 x86-64 PC 与 QEMU、ARM64 QEMU 上运行。核心机制是系统级 agent 服务：应用声明带类型与风险级别的动作，agent 通过与键鼠相同的代码路径操作应用，破坏性操作需用户确认；支持本地语言模型或接入 Anthropic/OpenAI 的服务模型（仅对话文本出网）。包含完整桌面环境（浏览器、文件、终端、包管理器）与 Linux 兼容层，可装盘或与 Windows/Linux 共存。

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

- 从微内核到应用的完整 Rust 操作系统，x86-64/ARM64 可运行
- agent 通过应用声明的类型化动作操作软件，超过 100 个内置动作
- 敏感与破坏性动作需用户确认，仅桌面 shell 可代答
- 支持本地模型与 Anthropic/OpenAI 服务模型双路径

## 适用场景

- 在 QEMU 中体验带系统级 agent 的桌面环境
- 把一台 x86-64 PC 装成 agent 可操作整个系统的桌面
- 以 Rust 应用声明动作接入系统 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The Agentic-Native Operating System**
> L17: Say *"Hey Veda, switch my wallpaper to the dunes"* and it is done. The agent
> L24:  Actions, not screen scraping Applications declare typed actions that run the same code as the keyboard and mouse. 

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 107 --> 200
    line [114, 115, 116, 117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183, 186, 193]
```

2026-11-25 114 → 2026-12-24 193（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9d877adf3eca` · [字段定义](../../DATASET.md)*
