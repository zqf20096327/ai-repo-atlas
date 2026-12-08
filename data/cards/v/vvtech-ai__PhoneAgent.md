# vvtech-ai/PhoneAgent

⭐ 35 · Dart · Apache-2.0 · 推送 2026-11-05 · [GitHub](https://github.com/vvtech-ai/PhoneAgent) · 组织维护 · 中文 README

**面向消费者：用语音或文本下发任务，AI 代理真实打电话并回传结果**

开源 Android 客户端，用于真实电话任务：用户以语音或文本描述订餐、通知、跨语言通话等请求，应用补全时间、地点、联系人等关键信息，经确认后执行受支持的通话流程，回传通话状态、转写与任务结果。架构上分为 Agent（任务决策与编排）、语音模型（ASR/LLM/TTS 级联或端到端 Realtime Voice，经托管服务切换）与 SIP 通信网络三层。客户端源码公开可本地构建（Flutter/Dart），但后端不开源，应用处于受控测试阶段，需邀请码激活，连接托管服务。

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

- 语音/文本建任务，确认后执行通话并回传转写与结果
- 两种语音模型集成路径：级联 ASR+LLM+TTS 与端到端 Realtime Voice
- 实时翻译通话，双语转写与翻译展示
- 客户端源码开放，Flutter 本地构建，默认连托管服务

## 适用场景

- 让 AI 代理打电话订餐厅并拿到通话结果
- 跨语言通话时显示双方转写与翻译
- 整理联系人后由 AI 拨打会议邀请并汇总结果

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **An open-source intelligent Agent built for real phone tasks.**
> L61: PhoneAgent separates task decisions, voice interaction, and phone connectivity. The Agent decides what to do and wh
> L176: |Included in This Repository|Not Included in This Repository|

## 星数曲线

```mermaid
xychart-beta
    title "vvtech-ai/PhoneAgent 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-12-04", "2026-12-08"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-08 33 → 2026-12-08 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9627a2ee446c` · [字段定义](../../DATASET.md)*
