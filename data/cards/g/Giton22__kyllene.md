# Giton22/kyllene

⭐ 463 · Kotlin · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Giton22/kyllene) · [官网](https://kyllene.app) · 个人维护

**自托管 Hermes Agent 的 Android/手表客户端：聊天、审批命令**

Kyllene 是连接用户自托管 Hermes gateway 的开源客户端（MIT），支持 Android 8.0+、Wear OS、Pebble 手表与实验性 Linux/Windows/macOS 桌面端。应用与 gateway 直连，无服务器无账号：提供流式对话（Markdown/代码/TeX/推理过程）、命令审批与 sudo/密钥提示处理、子代理与后台进程管理、成本与 token 统计、定时任务、bot/房间聊天，以及端到端加密推送与本地加密离线副本。要求 gateway 侧运行 Hermes Agent 0.22.0+ 的 dashboard。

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

- 流式对话支持 Markdown、代码高亮、TeX、推理与工具活动展示
- 命令审批/提问/sudo/密码提示，可从系统通知内直接处理
- 子代理、后台进程与检查点的查看、停止与恢复
- 支持 Wear OS 与 Pebble 手表端对话与提醒

## 适用场景

- 在手机或手表上远程查看并审批自托管 Hermes agent 的操作
- 管理多个 gateway、bot 与定时任务
- 在无法直连时读取本地加密的离线聊天记录

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A free, open-source Android app for Hermes Agent.**
> L22: Kyllene connects to the `hermes dashboard` you already run on a server, homelab, VPS or Tailnet, the
> L129: |**Hermes Agent**|Hermes Agent 0.22.0 or newer (tested to 0.23.4), with the dashboard running (`hermes dashboard`)

## 星数曲线

```mermaid
xychart-beta
    title "Giton22/kyllene 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 185 --> 488
    line [210, 215, 224, 264, 271, 275, 281, 282, 287, 289, 293, 300, 301, 305, 307, 308, 314, 331, 345, 352, 394, 405, 414, 427, 449, 463]
```

2026-10-31 210 → 2026-12-05 463（+253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `089141ac95f2` · [字段定义](../../DATASET.md)*
