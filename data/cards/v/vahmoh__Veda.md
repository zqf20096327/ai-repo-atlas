# vahmoh/Veda

⭐ 256 · Rust · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内嵌 AI 代理的 Rust 桌面操作系统，可当桌面也可交屏给代理**

用 Rust 编写的操作系统，从 UEFI 引导器、微内核到窗口系统与应用全部为 Rust。代理为开机即运行的服务，通过与应用键盘/鼠标相同的类型化操作（内置超 100 项）在全部应用中工作，不可撤销的操作需用户同意。提供桌面模式与代理模式（Super+A 切换），语言模型默认在本机运行，也可配置 Anthropic 或 OpenAI 的服务模型。可在 QEMU 中运行、写入 USB 启动盘或安装到 PC 磁盘，支持 ARM64 构建。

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

- 内嵌系统级代理，应用声明类型化操作，与键鼠执行同一代码路径
- 同意机制：敏感/破坏性操作由系统扣留等待用户允许
- 桌面模式与代理模式双模式切换，窗口状态保留
- 语言模型、语音与唤醒词均在本机运行，模型可更换

## 适用场景

- 在 QEMU 或实体 PC 上体验代理原生桌面环境
- 通过对话让代理操作应用完成壁纸、照片、音乐等任务
- 完全离线环境下运行本地模型的语音助手桌面
- 为应用开发代理可调用的类型化操作接口

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The Agentic-Native Operating System**
> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L24:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam

## 星数曲线

```mermaid
xychart-beta
    title "vahmoh/Veda 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 104 --> 269
    line [117, 118, 119, 118, 119, 121, 123, 128, 129, 130, 135, 137, 138, 160, 183, 186, 193, 211, 224, 256]
```

2026-11-28 117 → 2026-12-27 256（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `75ccc2f1f3fd` · [字段定义](../../DATASET.md)*
