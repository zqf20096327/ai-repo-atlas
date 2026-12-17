# vahmoh/Veda

⭐ 137 · Rust · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内置 AI Agent 的 Rust 桌面操作系统，双模式运行**

用 Rust 从 UEFI 引导器、微内核到窗口系统与应用编写的操作系统，构建时在 x86-64 Linux 上依赖 KVM，可在 QEMU 运行或写入 USB 启动。提供 Desktop Mode 与 Agentic Mode 两种模式（Super+A 切换）：前者以窗口方式使用应用，后者由对话驱动、Agent 逐步执行操作。应用通过类型化 Action 与 Agent 集成（内置 Action 超过 100 个），破坏性操作需用户确认；Agent 的模型、语音与名称为可配置项，语音需要 Deepgram API key。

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

- Desktop Mode 与 Agentic Mode 双模式，Super+A 切换
- 应用声明类型化 Action，与键盘鼠标走同一代码路径（内置超 100 个）
- 敏感与破坏性操作由系统强制用户确认
- Rust 微内核 + 用户态服务自重启，Linux 驱动运行在带 IOMMU 的驱动 VM 中

## 适用场景

- 在 QEMU 中体验 Agent 直接操作整个桌面环境
- 作为可从 USB 启动的 live 系统试用
- 开发可被 Agent 调用的桌面应用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L31: ## Two modes

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 109 --> 139
    line [111, 113, 114, 115, 116, 117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 137]
```

2026-11-18 111 → 2026-12-17 137（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f3bf8f588a1d` · [字段定义](../../DATASET.md)*
