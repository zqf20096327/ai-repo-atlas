# mahirgul/AiPBX

⭐ 184 · PHP · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/mahirgul/AiPBX) · [官网](https://aipbx.bid) · 个人维护

**基于 Asterisk 22 的自托管企业 IP PBX 与统一通信系统**

自托管企业电话系统，基于原生 Asterisk 22（PJSIP）与 PHP 8 MVC 门户构建，MIT 许可、无按席位收费。功能覆盖分机/中继/IVR/会议/传真、呼叫中心队列与报表、浏览器 WebRTC 软电话、群聊与视频会议，并提供 Android/iOS 原生应用。内置 AI 语音代理采用 Deepgram 流式 STT → LLM → TTS 级联与 Realtime 模式，支持预约冲突检查、知识库 RAG、本地 CPU TTS 与自然语言拨号计划助手。要求 Ubuntu Server 26.04 LTS+、2 GB 内存、10 GB 磁盘，通过一键脚本安装。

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

- 内置 AI 语音代理：Deepgram STT→LLM→TTS 级联与 Realtime 模式，含知识库 RAG 与本地 CPU TTS
- 原生 Asterisk 22 + PJSIP，覆盖分机、中继、IVR、传真（T.38/G.711）与呼叫中心队列
- 浏览器 WebRTC 软电话、Go WebSocket 群聊、SFU 视频会议及 Android/iOS 应用
- Nginx 443 单端口复用 HTTPS/WebRTC/TURNS/SIP-TLS，支持可选后量子 TLS

## 适用场景

- 为中小企业自托管一套完整 IP PBX 与呼叫中心
- 在电话系统中接入 AI 语音代理处理来电与预约
- 统一管理桌面话机、浏览器软电话与移动端通话和聊天
- 需要 GDPR/KVKK 等合规选项（录音提示、PII 脱敏、留存清理）的电话部署

## 场景标签

`语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L31: **AiPBX** is a self-hosted enterprise phone system built on **native Asterisk 22** with built-in AI voice agents, c
> L34: - **Built-in AI** — Cascade (Deepgram streaming STT → LLM → TTS) and Realtime voice agents (ARI/AudioSocket, includ

## 星数曲线

```mermaid
xychart-beta
    title "mahirgul/AiPBX 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 99 --> 191
    line [106, 109, 111, 112, 126, 140, 149, 153, 155, 156, 158, 165, 166, 168, 175, 178, 179, 182, 183, 184, 184]
```

2026-11-24 106 → 2026-12-23 184（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `40d014062a73` · [字段定义](../../DATASET.md)*
