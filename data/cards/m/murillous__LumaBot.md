# murillous/LumaBot

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/murillous/LumaBot) · 个人维护

**带个性化 AI 助手的 WhatsApp 机器人：贴纸、转录、摘要与提醒**

基于 Bridger 框架（@usebridger/*）和 Baileys 传输构建的 WhatsApp 机器人，以 TypeScript/pnpm 组织，附带 Vite+React 仪表盘。功能包括：AI 对话（Gemini/OpenAI/Claude/DeepSeek 多模型链带 fallback 与 tool calling）、贴纸制作与编辑、音频转录、聊天摘要、提醒、yt-dlp 链接下载、PDF 合并等。核心机制是插件体系：ai provider 各占一个插件，密钥经仪表盘加密存入 SQLite；运行时需 Node 24+、pnpm、PATH 中的 FFmpeg 与 yt-dlp，首启用 QR 或配对码连接。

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

- ai 插件提供多 provider 模型链，支持 fallback、tool calling 与原生搜索
- 贴纸制作/编辑、语音转录、聊天摘要、提醒、链接下载等命令集
- Vite+React 仪表盘管理模型链、密钥、插件开关、日志与审计
- Bridger 内核负责插件与传输，本仓库仅组合 bot 组件

## 适用场景

- 在 WhatsApp 个人号上部署带人格的 AI 对话助手
- 群聊中通过指令生成贴纸、转录语音、总结消息
- 为聊天机器人配置多模型 fallback 与用量成本监控

## 场景标签

`聊天机器人` `AI 助手` `图像视频处理` · 领域:对话与助手

## 证据(README 行号)

> L10: Bot de WhatsApp com a **Luma**, assistente virtual com personalidade: conversa por IA (Gemini,
> L222: |`ai`|Cadeia de modelos com fallback entre providers, tool calling e busca nativa. Oferece o serviço `ai` e os pon
> L223: |`ai-google`, `ai-openai`, `ai-anthropic`, `ai-deepseek`|Um provider de IA cada (Gemini, OpenAI, Claude, DeepSeek)

## 星数曲线

```mermaid
xychart-beta
    title "murillous/LumaBot 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-21"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-22 27 → 2026-12-21 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0fa867aebccc` · [字段定义](../../DATASET.md)*
