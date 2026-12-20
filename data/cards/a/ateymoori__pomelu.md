# ateymoori/pomelu

⭐ 28 · Dart · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/ateymoori/pomelu) · [官网](https://royan.se/pomelu/) · 组织维护

**为 Nous Research Hermes Agent 提供的开源 Android/iOS 移动客户端**

Flutter 编写的开源移动客户端，连接用户自托管的 Hermes Agent gateway，以聊天形式管理多个 bot：支持流式 Markdown 回答、双向语音/图片/视频/文件、命令一键审批、bot 提问卡片、定时任务管理，以及远程查看/接管 bot 的 Linux 桌面（Bot Screen）和 Android 语音通话。本体为纯客户端，无 agent 逻辑，需先运行 Hermes Agent 0.21.5+；无账户、无追踪，凭证存于系统钥匙库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Hermes profile 一个聊天，流式回答含工具活动与计划展示
- Bot Screen：实时观看并触控接管 bot 的 Linux 桌面
- 审批卡片、secret 输入与通知；Android 语音通话（OpenAI Realtime over WebRTC）
- 无账户无追踪，推送经不可读的密文中继

## 适用场景

- 在手机、折叠屏或平板上随时与自托管的 Hermes bot 聊天
- bot 执行命令时一键审批或回答 agent 提问
- 远程观看并接管 bot 在 Linux 桌面上的操作

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **Open-source mobile client for Hermes Agent by Nous Research.**
> L187: Pomelu is a pure client. It speaks JSON-RPC over WebSocket to the Hermes
> L31: Hermes Agent, the self-hosted AI

## 星数曲线

```mermaid
xychart-beta
    title "ateymoori/pomelu 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 13 --> 29
    line [14, 15, 16, 17, 20, 22, 23, 24, 25, 26, 27, 28, 27, 28, 28]
```

2026-11-21 14 → 2026-12-20 28（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d4839ab894c` · [字段定义](../../DATASET.md)*
