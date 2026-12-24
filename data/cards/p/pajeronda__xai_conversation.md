# pajeronda/xai_conversation

⭐ 33 · Python · GPL-3.0 · 推送 2026-10-29 · [GitHub](https://github.com/pajeronda/xai_conversation) · 个人维护

**为 Home Assistant 接入 xAI Grok 的对话代理集成，含语音服务**

面向 Home Assistant 用户的第三方自定义集成：通过官方 xAI Python SDK 将 Grok 接入 Assist 语音助手，作为对话代理使用。提供三种交互模式（基于 HA Intent Pipeline、Tool Calling、纯聊天），并附加 STT/TTS 语音服务、无状态 ask/photo_analysis 服务、Web/X 实时搜索、成本与 token 监控传感器及历史清理工具。支持 HACS 安装，需有效的 xAI API key，Voice API 另行计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种交互模式：Intent Pipeline、Tool Calling（含 YAML 自定义扩展工具）、纯聊天
- xAI Voice 的 STT/TTS 服务，支持流式播放与识别关键词配置
- 三种记忆模式：服务端记忆、加密 ZDR 本地 blob、本地聊天记录
- 成本/token/缓存效率监控传感器与 ask、photo_analysis 无状态服务

## 适用场景

- 用语音通过 Home Assistant Assist 控制智能家居并对话
- 在自动化中调用 Grok 处理传感器数据或分析门口摄像头快照
- 需要对对话上下文做本地加密存储（ZDR）的隐私场景
- 监控家庭 AI 使用的 token 消耗与 API 成本

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: A complete conversation agent integration for Home Assistant that offers multiple ways to manage your conversation 
> L200: - This custom component uses the official xAI Python SDK

## 星数曲线

```mermaid
xychart-beta
    title "pajeronda/xai_conversation 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-25 32 → 2026-12-24 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5735ba77eb8c` · [字段定义](../../DATASET.md)*
