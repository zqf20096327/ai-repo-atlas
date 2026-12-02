# shilp26/hermes-go

⭐ 49 · HTML · MIT · 推送 2026-11-24 · [GitHub](https://github.com/shilp26/hermes-go) · [官网](https://shilp26.github.io/hermes-go/) · 个人维护

**自托管 Hermes Agent 的 Android 移动客户端**

为 Hermes Agent（自托管或 Hermes Cloud）提供的原生 Android 客户端，通过 Google Play 分发，闭源、声明零遥测。连接自托管服务器时经一条提示完成 basic auth 配置、端口 9119 绑定与 Tailscale 检测；支持 LAN/Tailscale 直连或经 Hermes Cloud 门户接入。功能覆盖实时流式输出、语音对话、内联 artifacts、审批/队列/中断控制、Bots Mode 多 agent 协作、定时 routines、MCP 与模型管理等，支持 11 种界面语言。应用本体基于 Nous Research 的 Hermes Agent 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接自托管 Hermes Agent：basic auth 配置、端口 9119、Tailscale 检测一条提示完成
- Bots Mode：@ 交接、多 agent 讨论房、routines 定时任务、Build Team 可视化画布
- 语音听写与免提对话循环，通知含快速回复与 approve/deny 操作，声明无推送服务器
- 9 个界面分区、55 段、375 项功能的应用地图文档

## 适用场景

- 在手机上远程使用自托管 Hermes Agent 的全部能力
- 经 Tailscale 在外网安全连接家里的 agent 服务器
- 用 Bots Mode 组织多个 AI 队友协作并导出结论

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Your AI agent, in your pocket.**
> L17: Hermes Go is a **native Android client** for Hermes Agent — self-hosted or Hermes Cloud. It is not a chat wrapper —
> L26: > **Closed source.** The app is distributed through Google Play. No telemetry, no analytics, no tracking. Self-host

## 星数曲线

```mermaid
xychart-beta
    title "shilp26/hermes-go 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-21", "2026-11-25", "2026-12-02"]
    y-axis "stars" 41 --> 50
    line [43, 44, 42, 46, 47, 48, 49, 49]
```

2026-10-30 43 → 2026-12-02 49（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `8bcd8a8f6073` · [字段定义](../../DATASET.md)*
