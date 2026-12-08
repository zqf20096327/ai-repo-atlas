# AtomicBot-ai/Atomic-Chat

⭐ 2,376 · TypeScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) · [官网](https://atomic.chat) · 组织维护

**本地运行开源大模型的桌面 AI 应用与推理引擎**

基于 Tauri 的桌面/移动端应用，内置多引擎推理层（atomic-chat-core 管理下载、启动与请求路由），在本地 CPU/GPU/NPU 上运行文本、视觉、图像、视频与音频模型；同时在 localhost:1337 提供 OpenAI 兼容 API，供任意 agent、CLI 或 IDE 插件接入。支持多引擎切换、投机解码、KV 缓存量化，并可内置接入 OpenAI、Anthropic、Groq 等云服务。提供 macOS/Windows/Linux 安装包与 iOS/Android 客户端。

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

- 在 localhost:1337 提供 OpenAI 兼容 API，客户端仅需改 base_url
- 多引擎支持：llama.cpp、MLX、TensorRT-LLM、vLLM、SGLang、stable-diffusion.cpp、audio.cpp 等
- 覆盖文本/视觉/图像/视频/音频模型，含 MTP、DFlash、EAGLE-3 投机解码与 TurboQuant KV cache
- 一键启动 Claude Code、Codex CLI、Cline 等多个 agent 工具

## 适用场景

- 在个人电脑上离线运行开源大模型对话
- 为本地或云端 agent/CLI 工具提供本地模型推理后端
- 本地生成图像、视频与语音/音效
- 按硬件（Apple Silicon、NVIDIA、AMD NPU、Snapdragon）选择推理引擎

## 场景标签

`AI 助手` `图像生成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L39: Atomic Chat runs an **OpenAI-compatible server at `http://localhost:1337/v1`** — a drop-in replacement for the Open
> L100: Atomic Chat runs text, vision, image, video and audio models locally. Open **Settings → Providers** to install a p
> L141: The engines are driven by **atomic-chat-core** — the core of Atomic Chat, in its own repository. It doesn't do inf

## 星数曲线

```mermaid
xychart-beta
    title "AtomicBot-ai/Atomic-Chat 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1928 --> 2324
    line [1961, 1974, 1986, 1990, 1999, 2004, 2008, 2009, 2010, 2024, 2031, 2035, 2045, 2063, 2074, 2106, 2124, 2136, 2149, 2156, 2164, 2171, 2177, 2194, 2239, 2291, 2291]
```

2026-11-08 1,961 → 2026-12-08 2,291（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `98ded7cb2540` · [字段定义](../../DATASET.md)*
