# shilp26/hermes-go

⭐ 51 · HTML · MIT · 推送 2026-12-26 · [GitHub](https://github.com/shilp26/hermes-go) · [官网](https://shilp26.github.io/hermes-go/) · 个人维护

**自托管 Hermes Agent 的原生 Android 移动客户端**

面向自托管或 Hermes Cloud 用户提供的 Android 客户端，将 Hermes Agent 完整功能放到手机上：流式输出、推理行、工具时间线、语音对话、内联 artifact 预览，以及审批/sudo/秘钥/队列/会话控制。自托管场景提供一条提示词完成 basic auth 配置、端口绑定、Tailscale 检测与连接信息生成。应用本体闭源、经 Google Play 分发、声明零遥测；依赖服务端的 hermes-agent 安装。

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

- 9 个界面、55 个分区、402 项功能的客户端功能面
- Bots Mode：命名 AI 队友、@ 交接、群组讨论室与例行任务调度
- Hermes Live 后台保活，屏幕关闭时持续流式执行并本地通知
- 11 种界面语言，连接可走 LAN/Tailscale 或 Hermes Cloud

## 适用场景

- 在手机上随时查看和操控自托管 Hermes Agent 的会话
- 通过语音免手操作与 agent 对话
- 用 Bots Mode 组建多 agent 团队协作处理任务
- 经 Tailscale 在外网安全连回家中服务器上的 agent

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: A native mobile client for your Hermes Agent. For self-hosted setups, one prompt configures basic auth, binds port 9
> L17: Hermes Go is a **native Android client** for Hermes Agent — self-hosted or Hermes Cloud. It is not a chat wrapper —
> L26: > **Closed source.** The app is distributed through Google Play. No telemetry, no analytics, no tracking. Self-host

## 星数曲线

```mermaid
xychart-beta
    title "shilp26/hermes-go 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-31", "2027-01-02"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-12-03 49 → 2027-01-02 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `99475acd46d9` · [字段定义](../../DATASET.md)*
