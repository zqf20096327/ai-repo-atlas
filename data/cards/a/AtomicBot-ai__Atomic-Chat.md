# AtomicBot-ai/Atomic-Chat

⭐ 4,297 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](https://atomic.chat) · 组织维护

**本地运行开源 LLM 的桌面应用与推理引擎，带 OpenAI 兼容 API**

基于 Tauri 的本地 AI 应用与推理引擎管理器：在 macOS/Windows/Linux/移动端运行开放权重模型，通过 atomic-chat-core 管理多个推理后端（llama.cpp、MLX、vLLM、TensorRT-LLM 等），下载并启动引擎、路由本地与云端请求，并在 localhost:1337 提供 OpenAI 兼容 API，供任意 Agent/CLI/IDE 插件接入。支持文本、视觉、图像、视频与音频模型。桌面端提供安装包与 apt/dnf/AUR 包管理器安装；核心也可作为独立 CLI 或库运行。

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

- 多引擎管理：llama.cpp、MLX-VLM、vLLM、SGLang、TensorRT-LLM 等按硬件安装
- OpenAI 兼容本地服务器（127.0.0.1:1337），后端切换无需改客户端配置
- 内置云端 provider：OpenAI、Anthropic、Mistral、Groq、MiniMax、Qwen、Moonshot
- 覆盖文本/视觉/图像/视频/音频模型的本地推理

## 适用场景

- 在自己电脑上离线运行开放权重模型进行对话
- 为本地 Agent（Claude Code、Codex CLI 等）提供 OpenAI 兼容的本地模型端点
- 按硬件（Apple Silicon、NVIDIA/AMD/高通 NPU）选择推理后端

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L39: Atomic Chat runs an **OpenAI-compatible server at `http://localhost:1337/v1`** — a drop-in replacement for the Open
> L100: Atomic Chat runs text, vision, image, video and audio models locally. Open **Settings → Providers** to install a p
> L141: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1852 --> 4519
    line [2074, 2106, 2124, 2136, 2149, 2156, 2164, 2171, 2177, 2194, 2239, 2291, 2376, 2681, 2755, 2807, 2852, 2886, 2948, 3178, 3693, 3795, 3930, 4070, 4182, 4269, 4297]
```

2026-11-25 2,074 → 2026-12-24 4,297（+2,223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0ffa20eb11fd` · [字段定义](../../DATASET.md)*
