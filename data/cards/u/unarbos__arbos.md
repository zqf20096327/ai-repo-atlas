# unarbos/arbos

⭐ 34 · Rust · 推送 2026-12-03 · [GitHub](https://github.com/unarbos/arbos) · [官网](https://arbos.life) · 个人维护

**自托管的多 agent 协作信使：一个项目一个 agent，聊天即干活**

面向开发者的 AI agent 协作平台：通过 Mac/iPhone 应用或 arbosctl 终端与项目 agent 对话，agent 在用户自己的云端机器上执行任务，大活交给后台子 agent（pi/Prime/Claude Code 可选）并回写散文式报告。架构为 relay（签名、模型代理与计量、密钥保险库）+ 每用户一台 gVisor 沙盒机器 + Loro CRDT 多端同步。提供审批卡、ask_user 组件、定时 routines、Slack/Telegram 等渠道接入。可用官方托管服务或按 docs/self-host.md 自部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mac（GPUI）/iPhone/终端三端同一聊天文档（Loro CRDT）
- 子 agent 编排：每工作区最多 4 个、每机 8 个，经 harness 注册表运行
- 审批卡机制覆盖外发消息、连接器、vault 与本机命令，决策可审计
- relay 持有 provider 密钥，密钥不落到设备或机器

## 适用场景

- 在聊天里指挥项目 agent 完成编码任务并盯子 agent 进度
- 自托管整套 agent 基础设施，密钥与数据留在自己的服务器
- 通过 Slack/Telegram 等渠道远程给 agent 派活
- 用 cron/webhook 定时例程在离线时持续跑任务

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L15: Arbos is a messenger for working with AI agents. You talk to a project agent in a chat — on the Mac, on the iPhone,
> L42: - **Harness**: the main agent is **pi** with the `arbos-pi-ext` extension; every turn starts with a `route` call (`
> L43: - **Clients**: the Mac app, the iPhone app and `arbosctl` are peers of the same chat documents (Loro CRDT replicas)

## 星数曲线

```mermaid
xychart-beta
    title "unarbos/arbos 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [33, 32, 33, 34, 34]
```

2026-12-04 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `df3afae9d4d5` · [字段定义](../../DATASET.md)*
