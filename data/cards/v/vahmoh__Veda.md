# vahmoh/Veda

⭐ 137 · Rust · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**Rust 编写的内置 AI 代理的操作系统，桌面或代理两种模式**

以 Rust 从 UEFI 引导器、微内核到窗口系统与应用全部自研的操作系统，x86-64 PC 与 QEMU、ARM64 QEMU 上运行。代理作为系统服务从引导即存在，通过应用声明的类型化动作操作软件（内置动作超 100 个），不可撤销操作须经用户同意。桌面模式以窗口交互、代理辅助；代理模式由对话驱动。代理的模型、语音、唤醒词均为设置项，语音经 Deepgram，也可用本地运行的语言模型（仅文字）。GPL-3.0-only 许可，可装 USB live 系统或安装到磁盘与 Windows/Linux 并存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置代理服务：类型化动作机制，与键鼠同一代码路径操作应用
- 同意机制：敏感与破坏性操作须用户确认，仅桌面 shell 可应答
- Rust 微内核 + 用户态服务自重启，Linux 驱动运行于自研 hypervisor 的 VM 中
- 可切换本地语言模型或 Deepgram 云语音

## 适用场景

- 在专用硬件上体验代理与桌面一体化的操作系统
- 开发 agentic 应用并通过 ui toolkit 声明动作接入代理
- 在 QEMU 中研究微内核、驱动 VM 与窗口系统架构

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L23:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam
> L29:  A complete desktop Accounts for everyone who shares the computer, a compositing window system, a lock screen, scre

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 109 --> 139
    line [111, 113, 114, 115, 116, 117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 137]
```

2026-11-19 111 → 2026-12-18 137（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `73966d47ca5c` · [字段定义](../../DATASET.md)*
