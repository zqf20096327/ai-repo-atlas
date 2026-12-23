# murillous/LumaBot

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/murillous/LumaBot) · 个人维护

**基于 Bridger 的 WhatsApp 机器人：多模型 AI 助手 Luma 伴聊天与贴图**

TypeScript 编写的 WhatsApp 机器人，构建于 Bridger 框架之上，本仓库提供 transport（Baileys）、SQLite 存储与 Luma 插件。功能包括多模型 AI 对话（模型链与 fallback）、贴图制作与 AI 编辑、音频转录、聊天摘要、提醒、链接下载（yt-dlp）、PDF 处理。提供 React/Vite 仪表盘管理插件、密钥、日志、审计与 AI 用量指标；用户/角色/邀请机制，审计日志保留 1 年，联系人标识以假名存储。运行需 Node 24+、pnpm，WhatsApp 经 QR/配对码连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 模型链带 fallback、tool calling 与原生搜索，支持 Gemini/OpenAI/Claude/DeepSeek
- 贴图制作与 AI 编辑（!sticker/!editar），含音贴与链接转贴图
- 仪表盘集中管理模型链、插件热加载、日志、审计与 AI 成本指标
- 对话上下文插件：转录、预算摘要、长期记忆与读取工具

## 适用场景

- 给 WhatsApp 群聊配置一个可对话、可做贴图的 AI 助手
- 自动转录语音消息并摘要最近聊天内容
- 从链接下载视频并转为带声音的贴图
- 集中管理 AI 密钥、模型 fallback 与用量成本

## 场景标签

`聊天机器人` `图像视频处理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L10: Bot de WhatsApp com a **Luma**, assistente virtual com personalidade: conversa por IA (Gemini,
> L222: |`ai`|Cadeia de modelos com fallback entre providers, tool calling e busca nativa. Oferece o serviço `ai` e os pon

## 星数曲线

```mermaid
xychart-beta
    title "murillous/LumaBot 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-23"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-24 27 → 2026-12-23 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6c6a5931bb51` · [字段定义](../../DATASET.md)*
