# agents-io/PokeClaw

⭐ 1,219 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/agents-io/PokeClaw) · 个人维护 · 中文 README

**在安卓手机本机运行 LLM 控制手机的 AI 代理应用**

开源 Android 应用，将手机变为可由 AI 操作的设备：本机运行 Gemma 4（LiteRT-LM 原生工具调用），模型读取屏幕文本表示，自主从 tap/swipe/type/open_app 等工具集中选择并链式执行任务；Local 模式无需账号与 API key，另提供可选云模型处理复杂任务。文档给出 Pixel 8 Pro 实机基准（GPT-4.1 云模式 18/20 通过，本地 E2B 4/4 通过）并声明当前公开版本为 local-first 原型，面向更广设备兼容与通用技能扩展仍在推进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本机运行 Gemma 4 E2B，Local 模式无需账号与 API key
- 模型自主从 tap/swipe/send_message/auto_reply 等工具集中选择并链式执行
- 支持 WhatsApp 监控与基于上下文的自动回复
- 提供 Pixel 8 Pro 实机 CPU/GPU 基准数据

## 适用场景

- 让 AI 在手机上代为执行跨应用任务（发消息、装应用、搜索）
- 离线环境下在手机本地完成通知摘要、剪贴板解释等任务
- 监控特定联系人并自动生成上下文相关回复

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11: **PokeClaw**, also known as **PocketClaw**, is an open-source Android app for AI phone automation.
> L13: It can run Gemma 4 on-device for local, private phone control, and it also supports optional cloud models when you 
> L194: PokeClaw gives a small on-device LLM a set of tools (tap, swipe, type, open app, send message, enable auto-reply, 

## 星数曲线

```mermaid
xychart-beta
    title "agents-io/PokeClaw 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1175 --> 1223
    line [1179, 1181, 1180, 1181, 1182, 1183, 1186, 1187, 1188, 1189, 1191, 1192, 1196, 1197, 1202, 1204, 1206, 1207, 1208, 1210, 1211, 1215, 1218, 1219, 1219]
```

2026-11-29 1,179 → 2026-12-28 1,219（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b5a4a75e57fb` · [字段定义](../../DATASET.md)*
