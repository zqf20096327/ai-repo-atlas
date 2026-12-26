# vahmoh/Veda

⭐ 224 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内置 AI 代理的 Rust 桌面操作系统：可用作桌面或交给代理操作**

以 Rust 从零编写的操作系统，代理作为系统服务随启动常驻，通过与应用键盘鼠标同一套类型化动作（内置逾 100 个）操作所有应用，不可跳过的确认机制拦截敏感与破坏性操作。提供 Desktop 与 Agentic 两种模式，Super+A 切换且保留窗口状态。运行语言模型在本机执行，亦可配 Anthropic/OpenAI 的服务模型。支持在 QEMU 与 x86-64 实机（UEFI 启动、可装盘）及 ARM64 QEMU 上运行，附带完整桌面组件与包管理器。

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

- 代理以类型化动作操作应用，与键盘鼠标运行同一代码
- 确认机制由系统持有敏感与破坏性操作，仅桌面 shell 可应答
- 语言模型、语音与代理名称均为本机设置项，模型在本机运行
- Linux 驱动运行于自身 hypervisor 的 VM 中，由 IOMMU 隔离并可自动重启

## 适用场景

- 在 QEMU 或实体机上体验内置代理的操作系统
- 通过语音或文字让代理代为操作桌面应用
- 为本机运行的本地语言模型提供桌面与执行环境
- 为应用声明代理可调用的类型化动作接口

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The Agentic-Native Operating System**
> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L23:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 106 --> 234
    line [116, 117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183, 186, 193, 211, 224]
```

2026-11-27 116 → 2026-12-26 224（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `41ca42aa37bb` · [字段定义](../../DATASET.md)*
