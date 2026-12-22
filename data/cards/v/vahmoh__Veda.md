# vahmoh/Veda

⭐ 183 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内置语音/对话 Agent 的 Rust 微内核桌面操作系统**

以 Rust 编写的微内核操作系统：UEFI 引导、能力机制微内核、用户态服务、合成窗口系统与完整桌面（浏览器、编辑器、照片、音乐等内置应用）。Agent 从开机起作为系统服务运行，通过应用声明的类型化动作操作应用（内置动作 100+），敏感与不可撤销操作需用户确认。提供两种模式：Desktop Mode 下窗口操作、Agent 辅助；Agentic Mode 下用户说/打字，Agent 控制屏幕。可构建 ISO 从 USB 运行或安装到磁盘（可与其他系统共存）。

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

- Agent 通过应用声明的类型化动作操作，与键鼠同一代码路径，内置动作 100+
- 不可撤销操作的系统级确认机制（Consent）
- Rust 微内核 + 用户态服务自动重启 + IOMMU 隔离的 Linux 驱动 VM
- 语音唤醒（"Hey Veda"）与本地语言模型推理两条路径

## 适用场景

- 在 QEMU 或 x86-64 PC 上体验带 Agent 的桌面操作系统
- 通过说或打字让 Agent 代为操作桌面应用
- 为 Rust 应用声明类型化动作使其可被 Agent 操作

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The Agentic-Native Operating System**
> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L23:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 106 --> 190
    line [113, 114, 115, 116, 117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183]
```

2026-11-23 113 → 2026-12-22 183（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a0757d975b48` · [字段定义](../../DATASET.md)*
