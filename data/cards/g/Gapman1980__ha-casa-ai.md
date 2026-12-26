# Gapman1980/ha-casa-ai

⭐ 5 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Gapman1980/ha-casa-ai) · 个人维护

**Home Assistant 的免费 AI 语音与聊天助手，一键集成**

Home Assistant 集成（通过 HACS 安装），提供语音与文字助手：对话控制家居设备、朗读回复、识别说话者、记忆家庭规则。只需一个 Google Gemini 免费 API key，其余（Assist 语音助手、侧边栏面板、仪表盘卡片、实体）自动创建；多个 key 间自动切换，支持 Groq/OpenRouter 备用与 Ollama 本地后端。内置安全机制：锁、警报、车库等设备强制要求确认，摄像头与 GPS 不暴露。支持意大利语与英语，要求 Home Assistant 2026.12 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Gemini 免费 key 即可覆盖聊天、听、说
- 危险设备（锁/警报/车库）由代码强制要求确认，AI 无法绕过
- 多 key 自动切换：一个超额即用下一个
- 共享平板按声音识别说话者，声纹仅存指纹不出家门

## 适用场景

- 用语音或聊天控制家里的灯、窗帘、空调
- 家人共用墙挂平板时按声音区分不同用户
- 用自然语言句子写家庭规则让助手遵守

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Un assistente per Home Assistant che risponde a voce e per iscritto e comanda la casa, con le **AI gratuite**. Metti
> L8: A voice and chat assistant for Home Assistant that runs your home with **free AI models**. Enter one key: everything
> L17: - 🔑 **Una sola chiave gratuita** (Google Gemini) basta per chat, ascolto e voce

## 星数曲线

```mermaid
xychart-beta
    title "Gapman1980/ha-casa-ai 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f4209a5297e5` · [字段定义](../../DATASET.md)*
