# mahirgul/AiPBX

⭐ 156 · PHP · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/mahirgul/AiPBX) · [官网](https://aipbx.bid) · 个人维护

**自托管企业 IP PBX：内置 AI 语音客服的 unified 通信系统**

基于原生 Asterisk 22 的自托管企业电话系统，MIT 许可、无按席位收费。功能覆盖 PJSIP 分机/中继/IVR/会议/T.38 传真、呼叫中心（队列、监听/耳语/强插、报表导出）、WebRTC 网页软电话与 SFU 视频会议、Go WebSocket 聊天及 Android/iOS 原生应用。AI 部分：Cascade（STT→LLM→TTS）与 Realtime 语音 agent、知识库 RAG、本地 CPU TTS（Piper/Kokoro）、语音信箱摘要与话务评分。安装脚本面向 Ubuntu Server 26.04 LTS+，门户支持 23 种语言。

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

- 内置 Cascade（STT→LLM→TTS）与 Realtime AI 语音 agent（ARI/AudioSocket）
- 知识库 RAG、本地 CPU TTS（EMA/Piper/Kokoro）、语音信箱摘要与话务评分
- 呼叫中心：实时队列、监听/耳语/强插、PDF/XLSX 报表
- 443 端口多路复用：HTTPS/WebRTC/TURNS/SIP-TLS 单端口穿透防火墙

## 适用场景

- 企业自托管替换商业 PBX，零按席位费用
- 搭建带 AI 语音客服与呼叫中心的客服系统
- 浏览器与移动端统一的通话、聊天、视频会议
- 需 GDPR/HIPAA 等合规预设的通话录音与隐私管理

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L31: **AiPBX** is a self-hosted enterprise phone system built on **native Asterisk 22** with built-in AI voice agents, c
> L34: - **Built-in AI** — Cascade (STT → LLM → TTS) and Realtime voice agents (ARI/AudioSocket), Knowledge Base RAG, loca
> L36: - **Unified Communications** — in-browser WebRTC softphone, SFU video meetings with guest links, Go WebSocket chat,

## 星数曲线

```mermaid
xychart-beta
    title "mahirgul/AiPBX 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 22 --> 168
    line [34, 84, 87, 92, 95, 97, 99, 101, 103, 104, 106, 109, 111, 112, 126, 140, 149, 153, 155, 156, 156]
```

2026-11-07 34 → 2026-12-07 156（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `369dea3b5d6e` · [字段定义](../../DATASET.md)*
