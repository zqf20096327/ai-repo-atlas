# AtomicBot-ai/Atomic-Chat

⭐ 5,253 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](atomic.chat) · 组织维护

**本地运行开源大模型的桌面 AI 应用与推理引擎，全程离线**

基于 Tauri 的桌面端本地 AI 应用：从 HuggingFace 拉取 GGUF/MLX 等格式的开放权重模型，在 CPU/Metal/CUDA/Vulkan 等后端上运行文本、视觉、图像、视频与音频模型；内置多引擎管理（llama.cpp、MLX-VLM、TensorRT-LLM 等）、MTP/DFlash 投机解码、MCP 服务器接入与一键启动多种 agent CLI。核心组件 atomic-chat-core 在 localhost:1337 提供 OpenAI 兼容 API，可单独作为 CLI 或库运行。支持混用本地与云端模型（自带 key）。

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

- 多引擎管理：llama.cpp、MLX-VLM、TensorRT-LLM、vLLM、SGLang 等，按硬件安装
- localhost:1337 提供 OpenAI 兼容 API，客户端切换引擎无需改配置
- MTP/DFlash/EAGLE-3 投机解码与 TurboQuant KV cache
- 支持 MCP 服务器接入与一键启动 Claude Code、Codex CLI 等 agent

## 适用场景

- 在个人电脑上完全离线地运行和对话开源大模型
- 把本地模型作为 OpenAI 兼容 API 提供给本地 agent 或 IDE 插件
- 按自己的硬件（NPU/GPU/CPU）选择推理后端
- 在同一个界面里混用本地与云端模型

## 场景标签

`推理引擎` `多模态` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Local AI app and inference engine for agents. Run open-weight LLMs locally — private, on your machine.
> L91: - OpenAI-compatible server at `http://localhost:1337/v1` — drop-in replacement for the OpenAI SDK
> L143: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1863 --> 5561
    line [2171, 2177, 2194, 2239, 2291, 2376, 2681, 2755, 2807, 2852, 2886, 2948, 3178, 3693, 3795, 3930, 4070, 4182, 4269, 4297, 4421, 4507, 4585, 4682, 4978, 5140, 5253]
```

2026-12-03 2,171 → 2027-01-01 5,253（+3,082）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3b334cda83ad` · [字段定义](../../DATASET.md)*
