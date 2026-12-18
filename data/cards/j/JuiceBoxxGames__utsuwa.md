# JuiceBoxxGames/utsuwa

⭐ 172 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/JuiceBoxxGames/utsuwa) · [官网](https://www.utsuwa.ai) · 个人维护

**开源虚拟 AI 伴侣平台：3D VRM 形象+聊天+养成系统**

Utsuwa 是一个开源 AI 伴侣应用，以 3D VRM 虚拟形象呈现，用户可与之聊天、语音对话并伴随养成机制（ affection/trust 等多轴关系、8 个关系阶段、语义记忆）。技术栈为 SvelteKit，可选 Tauri 桌面端（macOS/Windows/Linux）。支持 8 个 LLM 提供商与本地模型，语音链路可全本地（Whisper STT+本地 TTS）；数据以 IndexedDB 存于本地。自带可选的日式恋爱模拟玩法（视觉小说事件、姿势库、AR 模式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 LLM 提供商支持及本地模型发现（Ollama/LM Studio）
- 全本地运行选项：本地 LLM+本地 TTS+本地 Whisper STT
- VRM 3D 形象：口型同步、触摸反应、情绪表情、AR 模式与照片模式
- MCP 工具接入（Home Assistant、SearXNG 图片搜索等）

## 适用场景

- 想要一个可本地运行、数据不出设备的 AI 虚拟伴侣
- 给 VRM 形象配聊天、语音和口型同步
- 在聊天中加入 MCP 工具让伴侣查询图片或控制家居

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L41: **Utsuwa is an open-source AI companion with 3D VRM avatars.** A platform where you can have a virtual companion th
> L66: - **LLM Integration**: Support for 8 LLM providers: OpenAI, Anthropic, Google, xAI, DeepSeek, Ollama, LM Studio, an

## 星数曲线

```mermaid
xychart-beta
    title "JuiceBoxxGames/utsuwa 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 150 --> 174
    line [152, 153, 154, 156, 157, 158, 160, 161, 162, 164, 166, 167, 168, 169, 171, 172]
```

2026-11-19 152 → 2026-12-18 172（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cbb20cb1e540` · [字段定义](../../DATASET.md)*
