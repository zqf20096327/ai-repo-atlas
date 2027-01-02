# mahirgul/AiPBX

⭐ 190 · PHP · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/mahirgul/AiPBX) · [官网](https://aipbx.bid) · 个人维护

**自托管企业 IP PBX：内置 AI 语音代理的电话与统一通信系统**

基于 Asterisk 22 与 PHP 8 的自托管企业电话系统，覆盖分机/中继/IVR、呼叫中心队列与报表、浏览器 WebRTC 软电话、团队聊天、传真、视频会议，并提供 Android/iOS 应用及统一收件箱（WhatsApp/Telegram/Messenger/SMS）。AI 部分包括级联式语音代理（流式 STT→LLM→TTS）、Realtime 语音代理、知识库 RAG、本地 CPU TTS/STT、语音留言摘要、通话评分与自然语言 Dialplan 助手。MIT 许可，提供 Ubuntu 一键安装脚本，要求 Ubuntu 26.04 LTS+、2GB 内存、10GB 磁盘。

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

- 内置 Cascade 流式 STT→LLM→TTS 与 Realtime 语音代理（支持 pt-PT）
- 本地 AI 路径：CPU TTS（Piper/Kokoro）+ 隔离 GPL 的 75 语言本地 STT（TinyASR）+ Silero VAD
- PJSIP 多端点分机、206 款话机自动配置、单端口 443 多路复用与 Active/Standby 高可用
- 13 个官方捆绑插件与 31 个社区签名插件（含 7 个零代码 Cloud AI 插件）

## 适用场景

- 为企业搭建带 AI 语音代理的自托管电话系统
- 管理呼叫中心队列、坐席监控与 KPI 报表
- 统一收件箱整合 WhatsApp/Telegram/Messenger/SMS 客户沟通
- 在本地/离线环境运行 CPU 级语音识别与合成

## 场景标签

`语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L32: **AiPBX** is a self-hosted enterprise phone system built on **native Asterisk 22** with built-in AI voice agents, c
> L35: - **Built-in AI** — Cascade (streaming STT → LLM → TTS) and Realtime voice agents (ARI/AudioSocket, including Europ

## 星数曲线

```mermaid
xychart-beta
    title "mahirgul/AiPBX 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 150 --> 192
    line [153, 155, 156, 158, 165, 166, 168, 175, 178, 179, 182, 183, 184, 185, 187, 188, 189, 189]
```

2026-12-04 153 → 2027-01-02 189（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `16137da736fd` · [字段定义](../../DATASET.md)*
