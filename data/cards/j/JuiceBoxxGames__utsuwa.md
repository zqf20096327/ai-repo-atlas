# JuiceBoxxGames/utsuwa

⭐ 173 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/JuiceBoxxGames/utsuwa) · [官网](https://www.utsuwa.ai) · 组织维护

**开源虚拟 AI 伴侣应用：3D 虚拟形象陪你聊天成长**

基于 SvelteKit/Tauri 的开源 AI 伴侣平台，桌面端支持 macOS/Windows/Linux，也可在浏览器中运行。核心机制：3D VRM 形象驱动（表情、动作、物理、口型同步）、8 家 LLM 供应商接入（含 Ollama/LM Studio 本地模型）、本地 Whisper 语音输入、多引擎 TTS、MCP 工具调用，以及恋爱养成式关系系统（8 个关系阶段、语义记忆、心情追踪）。数据全部经 IndexedDB 存储在本地。采用 AGPL-3.0 许可。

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

- 支持 8 家 LLM 供应商，含 Ollama/LM Studio 本地模型发现
- 全本地离线运行路径：本地 LLM + 本地 TTS + 本地 Whisper 语音识别
- 恋爱养成式关系系统：8 个关系阶段、多轴关系追踪、本地语义记忆（Transformers.js）
- VRM 3D 形象支持 AR 模式、拍照模式、桌面透明悬浮（Tauri 桌面应用）

## 适用场景

- 在桌面上养一个可视可对话的 AI 虚拟伴侣
- 断网环境下用本地模型跑通完整的语音陪伴体验
- 为 AI 伴侣应用找 Grok Companion 的开源替代方案

## 场景标签

`聊天机器人` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L41: **Utsuwa is an open-source AI companion with 3D VRM avatars.** A platform where you can have a virtual companion th
> L66: - **LLM Integration**: Support for 8 LLM providers: OpenAI, Anthropic, Google, xAI, DeepSeek, Ollama, LM Studio, an

## 星数曲线

```mermaid
xychart-beta
    title "JuiceBoxxGames/utsuwa 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 150 --> 175
    line [152, 153, 154, 156, 157, 158, 160, 161, 162, 164, 166, 167, 168, 169, 171, 172, 173]
```

2026-11-20 152 → 2026-12-19 173（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61faba006544` · [字段定义](../../DATASET.md)*
