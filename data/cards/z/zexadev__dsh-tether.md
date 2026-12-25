# zexadev/dsh-tether

⭐ 124 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/zexadev/dsh-tether) · [官网](https://dsh-tether.zexa.cc/) · 组织维护 · 中文 README

**手机远程使用电脑上的 DSH 编码代理，点对点直连**

DSH Tether 是 DeepSeek Harness (dsh) 的独立社区移动客户端插件，声明与 DeepSeek 无隶属关系。机器端经 dsh plugin 安装，手机端为 Android APK / iOS beta IPA；两端通过 iroh 打洞建立跨网直连，无需服务器、公网 IP 或同 Wi-Fi，回退中继仅承载密文。手机呈现 DSH 自身的网页界面（对话、工具调用、审批、设置），支持 6 位码配对、多机切换与审批系统通知。Android arm64 构建可在无电脑时于手机本地运行 dsh（内置 Node 24 与依赖，APK 约 100 MB）；iOS 构建仅在 CI 构建、需自行签名。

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

- iroh 点对点直连，无需架服务器与公网 IP，回退中继只见密文
- 使用 DSH 自身网页界面：对话、工具调用、审批与设置
- Android arm64 本地模式内置 Node 24 运行时，无需 Termux/命令/root
- 6 位 CSPRNG 配对码（10 分钟有效、3 次尝试）与 iroh QUIC/TLS 端到端加密

## 适用场景

- 外出时用手机查看并操作电脑上正在运行的 DSH 会话
- 代理等待审批时在手机锁屏接收通知并批准
- 没有电脑时在 Android 手机本地运行 dsh 聊天和读写文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Official repository: github.com/zexadev/dsh-tether — releases and issues live here; forks are not maintained by thi
> L29: DSH Tether carries the DeepSeek Harness web interface to your phone over a direct peer-to-peer connection. The agen
> L37: Reaching your own dev machine from a phone usually asks for one of two things: both ends on the same LAN, or a rela

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/dsh-tether 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 102 --> 126
    line [104, 105, 106, 108, 109, 111, 112, 113, 114, 116, 117, 118, 120, 121, 122, 123, 124, 124]
```

2026-11-26 104 → 2026-12-25 124（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `55c864ab1e45` · [字段定义](../../DATASET.md)*
