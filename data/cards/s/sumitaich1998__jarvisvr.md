# sumitaich1998/jarvisvr

⭐ 10 · Python · MIT · 推送 2026-06-10 · [GitHub](https://github.com/sumitaich1998/jarvisvr) · 个人维护

**Quest 3 混合现实中的多智能体语音助手操作系统**

在 Meta Quest 3 上运行的语音驱动 agentic 系统：LLM agent 接收语音指令，规划并调用工具，在透视混合现实中生成可抓取的全息 widget（42 种）。后端流式传输彩色透视相机、环境音频与视线焦点给视觉模型，实现实时多模态感知。架构上头显 shell（Unity 客户端）与 AI 大脑（agent 后端）通过版本化 WebSocket 协议解耦，双方均可替换。所有组件默认以确定性 mock provider 离线运行，无 API key 与硬件即可演示；无预编译 APK，Unity 客户端需本地构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 20 个 LLM provider 可安装时选择或头显内热切换
- 多模态感知：透视相机（1-3 fps 拉取）、环境音频、视线追踪
- 42 个 schema 校验的全息 widget 目录
- 版本化 WebSocket 协议提供 Python/C#/TypeScript 绑定

## 适用场景

- 在 Quest 3 中用语音查看天气、计时等并生成可操作的全息组件
- 对着现实物体提问：识别桌面物品、翻译标牌、辨识声音
- 在无 API key 的 mock 模式下离线体验完整流程

## 场景标签

`多智能体` `语音 Agent` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L22: JarvisVR turns the space around you into a programmable, conversational computer. Say *"Jarvis, show
> L54: - 🔌 **20 LLM providers** — OpenAI, Anthropic, Gemini, Groq, local Ollama/LM Studio/vLLM, … with an **install-time k
> L65: A headset **shell** (rendering + input) and an AI **brain** (reasoning) are fully decoupled across one

## 星数曲线

```mermaid
xychart-beta
    title "sumitaich1998/jarvisvr 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9c98c7e677fa` · [字段定义](../../DATASET.md)*
