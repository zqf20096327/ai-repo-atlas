# AtomicBot-ai/Atomic-Chat

⭐ 3,693 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](https://atomic.chat) · 组织维护

**本地运行开源大模型的桌面应用与推理引擎，带 OpenAI 兼容 API**

基于 Tauri/Node.js 的本地 AI 应用与推理引擎，支持 macOS/Windows/Linux 桌面端与 iOS/Android 移动端安装。核心是 atomic-chat-core：下载并启动多个推理后端（llama.cpp、MLX、TensorRT-LLM、vLLM 等），管理模型加载与请求路由，并在 localhost:1337 提供 OpenAI 兼容 API，供任意 agent、CLI 或 IDE 插件接入。支持本地与云厂商模型混用、MCP 服务器接入与一键启动多种 agent 工具。默认仅监听回环地址，数据保留在本机。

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

- OpenAI 兼容本地服务器（localhost:1337/v1），客户端仅需改 base_url
- 多推理引擎管理：llama.cpp、MLX-VLM、TensorRT-LLM、vLLM、SGLang、stable-diffusion.cpp、audio.cpp 等
- 支持 MTP、DFlash、EAGLE-3 等投机解码与 TurboQuant KV cache
- 内置 OpenAI/Anthropic/Mistral/Groq 等云厂商接入，本地与云可混用

## 适用场景

- 在个人电脑上完全离线运行开源大模型进行对话
- 为本地 agent/CLI/IDE 插件提供 OpenAI 兼容的推理后端
- 本地生成图像、视频与语音（TTS/音乐/音效）
- 接入多个 MCP 服务器扩展工具与文件访问

## 场景标签

`图像生成` `语音合成` `推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Local AI app and inference engine for agents. Run open-weight LLMs locally — private, on your machine.
> L100: Atomic Chat runs text, vision, image, video and audio models locally. Open **Settings → Providers** to install a p
> L141: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1894 --> 3294
    line [2010, 2024, 2031, 2035, 2045, 2063, 2074, 2106, 2124, 2136, 2149, 2156, 2164, 2171, 2177, 2194, 2239, 2291, 2376, 2681, 2755, 2807, 2852, 2886, 2948, 3178]
```

2026-11-18 2,010 → 2026-12-17 3,178（+1,168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f962228dfd0b` · [字段定义](../../DATASET.md)*
