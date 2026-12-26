# vahmoh/Veda

⭐ 224 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/vahmoh/Veda) · [官网](https://www.vedaos.org) · 个人维护

**内置 AI agent 的 Rust 桌面操作系统，可对话操作整机**

用 Rust 编写的操作系统，从 UEFI 引导、微内核到窗口系统和应用均为 Rust；agent 作为系统服务自启动，通过与应用相同的类型化动作代码（内置 100 余个动作）操作桌面，敏感与不可逆操作需用户确认。提供 Desktop Mode 与 Agentic Mode 两种模式，Super+A 切换。语言模型默认在本机运行，也可配置 Anthropic/OpenAI 的服务模型。支持 QEMU 运行、x86-64 物理机 USB live 启动与磁盘安装，ARM64 支持 QEMU。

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

- 微内核 Rust 操作系统，agent 作为用户态服务随系统启动
- 应用声明类型化动作供 agent 调用，内置动作超过 100 个
- 不可逆操作需桌面 shell 确认的同意机制
- 本地语言模型推理，或改用自带密钥的 Anthropic/OpenAI 服务模型

## 适用场景

- 在 QEMU 或物理机上体验带对话式 agent 的桌面系统
- 用语音或文字让 agent 代为操作桌面应用（换壁纸、播放音乐、删除照片等）
- 开发 agentic 应用：通过 ui toolkit 声明动作接入系统 agent

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: An operating system written in Rust, with an agent built into the system: use it as a desktop, or hand it the screen
> L23:  An agent in the system A service from boot that wakes when you say its name. Its model, its voice and even its nam
> L24:  Actions, not screen scraping Applications declare typed actions that run the same code as the keyboard and mouse. 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5a34534708b4` · [字段定义](../../DATASET.md)*
