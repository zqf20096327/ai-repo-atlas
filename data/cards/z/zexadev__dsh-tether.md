# zexadev/dsh-tether

⭐ 106 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/zexadev/dsh-tether) · [官网](https://dsh-tether.zexa.cc/) · 中文 README

**手机远程使用电脑上 DSH 编码代理的客户端，Android 可本地运行**

一个将 DeepSeek Harness（dsh）网页界面传送到手机的移动客户端插件：代理仍运行在开发机上，手机呈现 dsh 原生界面（对话、工具调用、审批、设置），通过 6 位配对码连接；跨网连接经 iroh 打洞实现点对点直连，失败时回退到仅见密文的转发。Android 另提供本地模式，APK 内置 Node 24 与 dsh 运行时，无需 Termux。机器侧通过 dsh 插件安装，手机侧提供 APK 与需自行签名的 iOS beta 包。README 声明此为独立社区项目，与 DeepSeek 无官方关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iroh 点对点直连跨网使用，回退转发仅传密文
- Android 本地模式：内置运行时免 Termux 直接运行 dsh
- 6 位 CSPRNG 配对码与 iroh TLS 端到端加密
- 审批请求以系统通知送达手机锁屏

## 适用场景

- 手机在 4G/5G 下远程操作家里开发机上的编码代理
- 外出没有电脑时在 Android 手机上直接跑 dsh
- 代理等待审批时在手机上收通知并批准

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: DSH Tether carries the DeepSeek Harness web interface to your phone over a direct peer-to-peer connection. The agen
> L35: Reaching your own dev machine from a phone usually asks for one of two things: both ends on the same LAN, or a rela
> L84: - **Install and go**: no Termux, no terminal, no commands, no root. Node 24 and the full dependency tree of dsh `0.

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/dsh-tether 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 73 --> 109
    line [79, 88, 87, 88, 89, 91, 92, 76, 96, 99, 101, 103, 104, 106, 105, 104, 105, 106, 106]
```

2026-10-27 79 → 2026-11-29 106（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bff0a93b3457` · [字段定义](../../DATASET.md)*
