# ShaerWare/AI_Secretary_System

⭐ 16 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ShaerWare/AI_Secretary_System) · [官网](https://ai-sekretar24.ru/) · 组织维护

**自托管 AI 销售助理：从聊天生成报价单，人工确认后发送**

面向中小企业销售团队的自托管助理：监听 WhatsApp 对话，自动识别报价请求，从实时商品目录检索条目生成商业报价草案，经理在 Telegram 中通过发送/编辑/取消按钮一键确认，流程中每条发送均需人工批准。为避免编造价格，目录检索无匹配时返回空列表。支持本地 LLM（vLLM，单张 RTX 3060 12GB）或云端模型，语音克隆与语音识别栈可完全离线运行。渠道覆盖 Telegram、WhatsApp、网页挂件、电话（SIM7600 调制解调器）与 Android 应用，界面支持俄/英/哈三语，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 报价草案须经经理在 Telegram 中人工确认才发送
- 目录检索无匹配即返回空结果，不生成编造价格
- 本地运行：vLLM + XTTS v2/OpenVoice 语音克隆 + Vosk/Whisper 语音识别
- Claude Code CLI 桥接为 OpenAI 兼容后端，自身提供 /v1/chat/completions API

## 适用场景

- 在 WhatsApp 中自动为客户起草商品报价单
- 要求报价不编造价格、全程私有化部署的销售场景
- 一个后台同时管理 Telegram/WhatsApp/网页挂件/电话客服
- 在单张消费级 GPU 上离线运行带语音能力的助理

## 场景标签

`语音合成` `语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: AI Secretary System — open-source, self-hosted AI sales assistant that drafts offers from chats and never invents pr
> L20: AI Secretary does the boring part and leaves the decision with a person. Everything runs on your own server, with a
> L34: Client request → live catalog search → confident matches go into the offer, the rest to the manager; never a made-u

## 星数曲线

```mermaid
xychart-beta
    title "ShaerWare/AI_Secretary_System 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `edf434218503` · [字段定义](../../DATASET.md)*
