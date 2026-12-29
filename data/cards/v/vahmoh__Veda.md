# vahmoh/Veda

⭐ 305 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内置系统级 agent 的 Rust 桌面操作系统，双模式切换**

用 Rust 编写的操作系统：能力型微内核、用户态服务、经hypervisor中的 Linux VM 驱动硬件，附带完整桌面（窗口系统、浏览器、文件管理器、终端等）。核心机制是系统级 agent：应用声明类型化动作供 agent 调用（内置超100个），危险操作需用户同意；提供本地语言模型（离线运行）或接入 Anthropic/OpenAI 模型的选项。限制：目前运行于 QEMU 或 x86-64 PC，构建需 Linux 主机与 KVM。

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

- 应用声明类型化动作，agent 经键盘鼠标同代码路径操作，内置动作超100个
- 同意机制：敏感与破坏性操作需用户批准，仅桌面 shell 可应答
- 本地运行语言模型与语音，Wi-Fi 关闭时 agent 仍可工作；也可用自己的 Anthropic/OpenAI key
- 微内核、用户态服务自动重启，Linux 驱动运行于受 IOMMU 约束的驱动 VM

## 适用场景

- 在 QEMU 中体验带内置 agent 的桌面系统
- 通过语音或文字让 agent 代为操作桌面应用
- 为 Rust 操作系统研究提供微内核与 agent 集成参考

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L24:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam
> L34:  Desktop Mode You work in windows; the agent assists from its corner. Veda in Desktop Mode: the wallpaper, desktop 

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 100 --> 323
    line [119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183, 186, 193, 211, 224, 256, 305, 305]
```

2026-11-30 119 → 2026-12-29 305（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c71ff8446594` · [字段定义](../../DATASET.md)*
