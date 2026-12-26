# AtomicBot-ai/Atomic-Chat

⭐ 4,507 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](https://atomic.chat) · 组织维护

**本地运行开源大模型的桌面聊天应用与推理引擎**

Tauri 桌面应用，用于在本地下载并运行 HuggingFace 上的开源权重模型（Llama、Gemma、Qwen、Mistral、Phi 等），支持文本、视觉、图像、视频与音频模型；本地默认仅监听 127.0.0.1，会话与密钥留在本机。核心机制是多引擎管理：内置 llama.cpp 多个构建、MLX-VLM、TensorRT-LLM、vLLM、SGLang 等后端，由 atomic-chat-core 统一下载、启动与路由，并对外提供 OpenAI 兼容 API（localhost:1337/v1）。另可接入 OpenAI、Anthropic 等云厂商 API。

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

- OpenAI 兼容本地服务器（localhost:1337/v1），可直接对接各类 agent/CLI/IDE 插件
- 多推理引擎管理：llama.cpp、MLX-VLM、TensorRT-LLM、vLLM、SGLang 等，切换无需改客户端配置
- 支持 MTP、DFlash、EAGLE-3 投机解码与 TurboQuant KV cache
- 内置 stable-diffusion.cpp 与 audio.cpp 构建生成图像、视频、语音与音乐

## 适用场景

- 在本机离线运行开源大模型进行对话
- 给本地 agent/CLI 工具提供 OpenAI 兼容的推理端点
- 在一台应用中管理多种本地推理后端与模型
- 本地生成图像、视频与语音音频

## 场景标签

`聊天机器人` `推理引擎` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5: Local AI app and inference engine for agents. Run open-weight LLMs locally — private, on your machine.
> L39: Atomic Chat runs an **OpenAI-compatible server at `http://localhost:1337/v1`** — a drop-in replacement for the Open
> L141: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1886 --> 4745
    line [2124, 2136, 2149, 2156, 2164, 2171, 2177, 2194, 2239, 2291, 2376, 2681, 2755, 2807, 2852, 2886, 2948, 3178, 3693, 3795, 3930, 4070, 4182, 4269, 4297, 4421, 4507]
```

2026-11-27 2,124 → 2026-12-26 4,507（+2,383）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a209acf23a3e` · [字段定义](../../DATASET.md)*
