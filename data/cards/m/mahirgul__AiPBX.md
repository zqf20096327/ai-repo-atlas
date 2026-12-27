# mahirgul/AiPBX

⭐ 188 · PHP · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/mahirgul/AiPBX) · [官网](https://aipbx.bid) · 个人维护

**自托管企业 IP 电话系统：含 AI 语音坐席与呼叫中心**

基于原生 Asterisk 22 的自托管企业电话系统，MIT 许可、无按席位收费，提供 Web 管理门户（PHP 8）、浏览器内 WebRTC 软电话、团队聊天、传真、呼叫中心队列监控与报表，以及 Android/iOS 客户端。AI 部分包括 Deepgram 流式 STT→LLM→TTS 语音坐席、知识库 RAG、本地 CPU TTS、语音信箱摘要与自然语言拨号助手。面向需要在自有服务器上运行完整通信系统的企业或个人管理员，通过 Ubuntu 安装脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Asterisk 22 + PJSIP：分机、中继、IVR、会议、T.38 传真与编解码模块自动安装
- 内置 AI 语音坐席：Deepgram 流式 STT→LLM→TTS 与 Realtime 模式，支持知识库 RAG
- 呼叫中心：实时队列、监听/耳语/插入、通话旅程时间线与 PDF/XLSX 导出
- 门户支持 24 种语言，13 个官方插件，REST API v1（OpenAPI 3.1）

## 适用场景

- 在公司自有服务器上搭建带 IVR 与队列的电话系统
- 用 AI 语音坐席自动接听并预约（含冲突检查）
- 浏览器与手机端统一接打电话、聊天与管理联系人
- 按 GDPR/HIPAA 等合规预设管理通话录音与隐私

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L31: **AiPBX** is a self-hosted enterprise phone system built on **native Asterisk 22** with built-in AI voice agents, c
> L34: - **Built-in AI** — Cascade (Deepgram streaming STT → LLM → TTS) and Realtime voice agents (ARI/AudioSocket, includ

## 星数曲线

```mermaid
xychart-beta
    title "mahirgul/AiPBX 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 104 --> 195
    line [111, 112, 126, 140, 149, 153, 155, 156, 158, 165, 166, 168, 175, 178, 179, 182, 183, 184, 185, 187, 188]
```

2026-11-28 111 → 2026-12-27 188（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `859fba683bdc` · [字段定义](../../DATASET.md)*
