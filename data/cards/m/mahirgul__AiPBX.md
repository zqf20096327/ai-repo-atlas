# mahirgul/AiPBX

⭐ 179 · PHP · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/mahirgul/AiPBX) · [官网](https://aipbx.bid) · 个人维护

**自托管企业 IP PBX 电话系统，内置 AI 语音坐席**

基于 Asterisk 22 + PHP 8 + MariaDB 的自托管企业电话与统一通信系统，MIT 许可、零坐席费。提供分机/中继/IVR、WebRTC 软电话、团队聊天、传真、呼叫中心队列与报表，配 Android/iOS 应用。AI 部分：STT→LLM→TTS 级联与 Realtime 语音坐席、知识库 RAG、本地 CPU TTS、语音信箱摘要与呼叫评分；另有自然语言拨号计划助手。经安装脚本部署于 Ubuntu，需 2 GB 内存与 10 GB 磁盘。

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

- 级联（STT→LLM→TTS）与 Realtime 语音坐席（ARI/AudioSocket）
- 知识库 RAG 与本地 CPU TTS（EMA、Piper、Kokoro）
- 呼叫中心：实时队列、监听/耳语/强插、PDF/XLSX 报表
- Nginx 443 单端口复用 HTTPS/WebRTC/TURNS/SIP-TLS

## 适用场景

- 搭建自托管的企业电话系统与呼叫中心
- 为客服热线配置 AI 语音坐席与知识库问答
- 统一管理桌面话机、浏览器软电话与手机分机

## 场景标签

`语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L31: **AiPBX** is a self-hosted enterprise phone system built on **native Asterisk 22** with built-in AI voice agents, c
> L34: - **Built-in AI** — Cascade (STT → LLM → TTS) and Realtime voice agents (ARI/AudioSocket), Knowledge Base RAG, loca

## 星数曲线

```mermaid
xychart-beta
    title "mahirgul/AiPBX 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 96 --> 185
    line [103, 104, 106, 109, 111, 112, 126, 140, 149, 153, 155, 156, 158, 165, 166, 168, 175, 178]
```

2026-11-18 103 → 2026-12-17 178（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `454b41551c99` · [字段定义](../../DATASET.md)*
