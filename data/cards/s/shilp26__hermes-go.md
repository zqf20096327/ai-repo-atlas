# shilp26/hermes-go

⭐ 50 · HTML · MIT · 推送 2026-12-01 · [GitHub](https://github.com/shilp26/hermes-go) · [官网](https://shilp26.github.io/hermes-go/) · 个人维护

**自托管 Hermes Agent 的原生 Android 移动客户端**

面向自托管或 Hermes Cloud 用户的 Hermes Agent 原生 Android 客户端，通过 Google Play 分发，闭源、声明零遥测。连接自托管服务器需配置 basic auth 与 9119 端口，支持经 LAN、Tailscale 或 TLS 反向代理直连，或经 Hermes Cloud 门户接入。功能覆盖实时流式输出、语音对话、artifacts 预览、审批/队列/会话控制、Bots Mode 多 agent 协作、定时任务与 11 种界面语言。基于 Nous Research 的 Hermes Agent 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Android 客户端，通过 Google Play 分发，声明零遥测
- 自托管直连：LAN/Tailscale/TLS 反代，或经 Hermes Cloud 门户接入
- Bots Mode 提供命名 AI 队友、@ 移交、bot 群组与例程调度
- 支持实时流式输出、语音对话、审批/队列/中断等会话控制

## 适用场景

- 在手机上远程使用自托管的 Hermes Agent
- 通过 Tailscale 在外网安全连接家中服务器上的 agent
- 在移动端管理多个 AI 队友的对话与定时任务

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Hermes Go is a **native Android client** for Hermes Agent — self-hosted or Hermes Cloud. It is not a chat wrapper —
> L26: > **Closed source.** The app is distributed through Google Play. No telemetry, no analytics, no tracking. Self-host

## 星数曲线

```mermaid
xychart-beta
    title "shilp26/hermes-go 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-14", "2026-11-21", "2026-11-25", "2026-12-07", "2026-12-08"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 50]
```

2026-11-08 46 → 2026-12-08 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ca8214927cbf` · [字段定义](../../DATASET.md)*
