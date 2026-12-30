# AtomicBot-ai/Atomic-Chat

⭐ 4,978 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](https://atomic.chat) · 组织维护

**本地运行开源大模型的桌面 AI 应用与推理引擎，完全离线**

基于 Tauri 的桌面端本地 AI 应用，可在 macOS/Windows/Linux 上本地运行 HuggingFace 上的开源权重模型，并内置 OpenAI 兼容 API 服务器（localhost:1337/v1），供任意 agent/CLI/IDE 插件接入。核心组件 atomic-chat-core 管理多个推理后端（llama.cpp、MLX、TensorRT-LLM、vLLM、SGLang 等），支持文本、视觉、图像、视频与音频模型；同时可配置 OpenAI/Anthropic/Groq 等云厂商 API 混合使用。提供桌面安装包、Linux 包管理器安装及 iOS/Android 移动端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地 API 服务器（localhost:1337/v1），可作为 OpenAI SDK 的替换接入任意客户端
- 管理十余个推理后端：llama.cpp/MLX/TensorRT-LLM/vLLM/SGLang/stable-diffusion.cpp/audio.cpp 等，覆盖文本、视觉、图像、视频、音频
- 支持 MTP/DFlash/EAGLE-3 投机解码与 TurboQuant KV cache 等加速机制
- 支持一键启动 Claude Code、Codex CLI、Cline 等多个 agent，并可连接多个 MCP 服务器

## 适用场景

- 在个人电脑上完全离线、私密地运行开源大模型聊天
- 把本地模型通过 OpenAI 兼容 API 接入自己的 agent 或 IDE 插件
- 本地生成图像、视频、语音与音乐
- 混合使用本地与云端模型并按对话切换

## 场景标签

`推理引擎` `AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5: Local AI app and inference engine for agents. Run open-weight LLMs locally — private, on your machine.
> L143: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1874 --> 5260
    line [2156, 2164, 2171, 2177, 2194, 2239, 2291, 2376, 2681, 2755, 2807, 2852, 2886, 2948, 3178, 3693, 3795, 3930, 4070, 4182, 4269, 4297, 4421, 4507, 4585, 4682, 4978]
```

2026-12-01 2,156 → 2026-12-30 4,978（+2,822）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d4d8e5581381` · [字段定义](../../DATASET.md)*
