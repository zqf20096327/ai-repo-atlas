# metiutek/Vortelio

⭐ 25 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/metiutek/Vortelio) · [官网](https://metiu.xyz/projects/vortelio/) · 个人维护

**本地离线运行 LLM/图像/语音/视频/3D 模型的单二进制 AI 平台**

以单个 Go 二进制加内置 Web UI 的形式，在本地运行多模态模型：LLM 走 llama.cpp/GGUF 后端，图像用 diffusers（Stable Diffusion/SDXL/FLUX），语音用 faster-whisper 与 Kokoro/Bark，另有视频与 3D 生成。暴露 OpenAI 兼容与 Ollama 兼容 API，可将云端 API 作为代理。内置 CrewAI 多 agent 编排与终端编码 agent。安装依赖 uv，支持 Windows 安装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行 LLM/图像/语音/视频/3D 多模态模型
- OpenAI 与 Ollama 兼容 API，改 base_url 即可接入现有 SDK
- 内置 CrewAI 可视化多 agent 编排与本地编码 agent
- 自动检测 CUDA/ROCm/Metal/CPU

## 适用场景

- 在无云、无 API key 的本地环境运行和调用各类 AI 模型
- 为已有的 OpenAI SDK/LangChain 代码切换到本地模型后端
- 用本地模型搭建多 agent 协作任务流水线
- 在终端用本地模型运行编码 agent

## 场景标签

`推理引擎` `图像生成` `多智能体` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Vortelio is an open-source, local AI platform** that lets you run LLMs, generate images with Stable Diffusion, tra
> L155: - 🔌 **API compatibility** — drop-in for OpenAI `/v1/chat/completions` and Ollama `/api/chat`
> L161: - ⚙️ **Hardware aware** — auto-detects CUDA, ROCm, Metal, CPU

## 星数曲线

```mermaid
xychart-beta
    title "metiutek/Vortelio 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-30", "2027-01-01"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-03 23 → 2027-01-01 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `668570cbedce` · [字段定义](../../DATASET.md)*
