# zexadev/dsh-tether

⭐ 114 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/zexadev/dsh-tether) · [官网](https://dsh-tether.zexa.cc/) · 个人维护 · 中文 README

**手机远程使用电脑上 DeepSeek Harness 的点对点客户端**

以 dsh 插件加手机 App 形式提供的远程客户端：将电脑上运行的 DeepSeek Harness 网页界面经 iroh 点对点直连传到手机，保留会话、工具调用、审批与设置等原有界面，不重写实现。配对用 6 位码与二维码，跨网络无需公共 IP、自建中继或同一 Wi-Fi，打洞失败时回退到只传输密文的中继。Android 另提供本地模式，APK 内打包 Node 24 运行时与 dsh 依赖，可离线解包直接在手机上运行 dsh；iOS 版为 beta 且需自行签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 iroh 的跨网点对点直连，回退中继只见密文
- Android 本地模式内置 Node 24 与 dsh 依赖树，免 Termux 免命令
- 传输 DSH 自带完整界面（会话/工具调用/审批/设置）并做窄屏适配
- 审批等待时推送系统通知，6 位 CSPRNG 码配对 + iroh TLS 密钥验证

## 适用场景

- 手机在 4G/5G 下远程操作家里开发机上的编程 agent
- 没有电脑时在 Android 手机本地运行 dsh 会话
- 在多台已配对电脑之间切换并审批 agent 的工具调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: DSH Tether carries the DeepSeek Harness web interface to your phone over a direct peer-to-peer connection. The agen
> L37: Reaching your own dev machine from a phone usually asks for one of two things: both ends on the same LAN, or a rela

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/dsh-tether 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 95 --> 115
    line [96, 99, 101, 103, 104, 106, 105, 104, 105, 106, 108, 109, 111, 112, 113, 114, 114]
```

2026-11-08 96 → 2026-12-08 114（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7b088520bc11` · [字段定义](../../DATASET.md)*
