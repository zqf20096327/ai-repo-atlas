# rakanssh/hakawati

⭐ 30 · TypeScript · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/rakanssh/hakawati) · [官网](https://hakawati.dev) · 个人维护

**跨平台 AI 文字冒险游戏，自带推理可接入，支持端到端加密同步**

基于 Tauri 的开源 AI 文字冒险应用，覆盖 Windows/macOS/Linux/Android/iOS。核心机制是 Bring Your Own Inference：应用本身不带模型或 API 额度，用户通过 ChatGPT 订阅、API key 或本地模型服务器接入叙事模型；Game Master 模式要求支持 tool calling 的模型（实验性）。支持故事卡、角色属性与背包跟踪、场景编辑器与公开发布、语音输入/朗读、内置可操作应用的助手，以及跨设备 E2EE 同步（需注册账号）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台覆盖（桌面+移动端），数据本地保存，账号同步为端到端加密
- 预设 OpenRouter/OpenAI/NanoGPT，支持任意 OpenAI 兼容地址及 LM Studio/Ollama/LocalAI 本地服务器
- Game Master 模式由 AI 维护角色背包与属性（需 tool calling）
- 内置助手可通过 tool calling 编辑场景、生成故事卡等应用操作

## 适用场景

- 用本地模型离线玩 AI 文字冒险游戏
- 在不同设备间加密同步我的冒险进度
- 编写并发布自己的场景供其他玩家使用
- 用语音对话和朗读代替打字阅读

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L9: Hakawati is a free and open-source AI text adventure for Windows, macOS, Linux,
> L10: Android, and iOS. Bring your own inference with a ChatGPT sub, API key, or local model.
> L50: Hakawati doesn't come with a model or API credits. Your requests go to the

## 星数曲线

```mermaid
xychart-beta
    title "rakanssh/hakawati 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-24", "2026-12-26"]
    y-axis "stars" 23 --> 31
    line [24, 25, 28, 29, 30, 30]
```

2026-11-27 24 → 2026-12-26 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a5f2e495aa4e` · [字段定义](../../DATASET.md)*
