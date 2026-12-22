# Nikhil-creat/dhoom

⭐ 4 · JavaScript · 推送 2026-11-08 · [GitHub](https://github.com/Nikhil-creat/dhoom) · [官网](https://nikhil-creat.github.io/dhoom/) · 个人维护

**给音乐听众的 AI 音乐流媒体 PWA：AI DJ、同步听歌房、卡拉OK歌词**

全栈音乐流媒体平台：React + Vite PWA 前端、Node/Express API、WebSocket 实时通信、Supabase 持久化。播放侧提供队列管理、3-band EQ、8D 空间音频、响度均衡等音频引擎功能；AI 侧包括 AI DJ（自然语言描述氛围生成歌单，支持 Groq LLM 或内置情绪引擎）、带工具调用的 Agentic 助手、BM25 RAG 知识问答、PyTorch CNN 流派标注服务（Docker 部署）。社交侧支持实时同步的 Listen Together 房间与聊天。种子曲目为占位演示音频，商用版权曲目需自行获得授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI DJ：英文/泰卢固语/Tenglish 描述氛围生成歌单（Groq LLM 或内置情绪引擎）
- Listen Together 实时同步听歌房间与 WebSocket 聊天
- 时间同步卡拉OK歌词（LRCLIB 或自传 .lrc）与泰卢固语语音搜索
- PyTorch CNN 流派标注服务（Docker）与 BM25 RAG 问答

## 适用场景

- 描述想要的氛围，让 AI DJ 生成歌单
- 和朋友在同步房间里一起听歌聊天
- 上传自有的泰卢固民谣等授权曲目并自动打流派标签

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L1: # 🥁 Dhoom v3 — AI-powered Music Streaming Platform
> L3: React + Vite PWA · Node/Express API · WebSockets · Web Audio · optional Groq LLM

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/dhoom 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a2998229b4c0` · [字段定义](../../DATASET.md)*
