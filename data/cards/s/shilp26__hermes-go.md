# shilp26/hermes-go

⭐ 50 · HTML · MIT · 推送 2026-12-16 · [GitHub](https://github.com/shilp26/hermes-go) · [官网](https://shilp26.github.io/hermes-go/) · 个人维护

**自托管 Hermes Agent 的原生 Android 移动客户端**

为 Hermes Agent（自托管或 Hermes Cloud）提供的原生 Android 客户端，通过 Google Play 分发，闭源、声明零遥测。提供实时流式输出、语音对话、内联 artifacts 预览、审批与密钥管理、队列与运行控制、健康/日志/运维面板等功能，共 9 个界面 396 项功能。自托管场景走局域网或 Tailscale 直连服务器（端口 9119，basic auth），Hermes Cloud 场景经门户登录。支持 Bots Mode 多智能体协作、定时例程与 11 种界面语言。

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

- 连接自托管 Hermes Agent：局域网、Tailscale 或域名 TLS 反代（端口 9119）
- 实时流式输出：推理行、工具时间线、内联图像/音频/HTML 预览
- Bots Mode：@ 移交、多智能体讨论室、共识提炼、定时例程
- 语音输入输出与 Hermes Live 后台保持运行（无推送服务器，本地通知）

## 适用场景

- 在手机上远程操控自托管的 Hermes Agent 会话
- 通过 Tailscale 在外网安全直连家里的 agent 服务器
- 用多个命名 AI 队友分工协作并导出交付物
- 用语音免提方式与 agent 对话

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: A native mobile client for your Hermes Agent. For self-hosted setups, one prompt configures basic auth, binds port 9
> L17: Hermes Go is a **native Android client** for Hermes Agent — self-hosted or Hermes Cloud. It is not a chat wrapper —
> L26: > **Closed source.** The app is distributed through Google Play. No telemetry, no analytics, no tracking. Self-host

## 星数曲线

```mermaid
xychart-beta
    title "shilp26/hermes-go 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-07", "2026-12-19"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-20 47 → 2026-12-19 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9dd8b1de7a90` · [字段定义](../../DATASET.md)*
