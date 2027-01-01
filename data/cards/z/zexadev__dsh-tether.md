# zexadev/dsh-tether

⭐ 127 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zexadev/dsh-tether) · [官网](https://dsh-tether.zexa.cc/) · 个人维护 · 中文 README

**手机远程使用电脑上 DeepSeek Harness 的点对点客户端**

作为 DSH（DeepSeek Harness）web 插件与手机 App 的一套组件：通过 iroh 在手机与开发机之间建立点对点 QUIC/TLS 连接，打洞失败时回退到仅传输密文的 relay；手机端呈现 DSH 原生界面（会话、工具调用、审批、设置），支持 6 位配对码配对多台机器、审批系统通知。Android 另提供本地模式，APK 内置 Node 24 与 dsh 运行时，可脱离电脑直接运行；iOS 为 beta，需自行签名。独立社区项目，与 DeepSeek 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 跨网点对点直连（iroh 打洞），无服务器、无同网要求，relay 回退仅见密文
- 手机呈现 DSH 原生完整界面而非重新实现，含审批通知
- Android 本地模式：APK 内置 Node 24 与 dsh 依赖树，免 Termux 离线解包运行
- 6 位 CSPRNG 配对码 + iroh TLS 公钥鉴权的多机配对管理

## 适用场景

- 手机在 4G/5G 下远程操作家里开发机上的编码 agent 会话与审批
- 出差或没有电脑时在 Android 手机本地直接跑 dsh
- 同时配对并切换多台开发机，无需公网 IP 或自建中继

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: DSH Tether carries the DeepSeek Harness web interface to your phone over a direct peer-to-peer connection. The agen
> L31: When there is no machine around, the same app can run DSH on the phone itself (Android) — see Local mode.
> L75: - **Install and go**: no Termux, no terminal, no commands, no root. Node 24 and the full dependency tree of dsh `0.

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/dsh-tether 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 107 --> 128
    line [108, 109, 111, 112, 113, 114, 116, 117, 118, 120, 121, 122, 123, 124, 126, 127, 127]
```

2026-12-02 108 → 2027-01-01 127（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `25f12f170435` · [字段定义](../../DATASET.md)*
