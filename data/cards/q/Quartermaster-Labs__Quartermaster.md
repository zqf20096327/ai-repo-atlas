# Quartermaster-Labs/Quartermaster

⭐ 40 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermaster-labs.github.io/Quartermaster/) · 个人维护

**家庭本地 AI 推理编排平台：自动配置模型并统一 API**

单 Go 二进制加一个 YAML 的本地推理平台，自身不运行模型，而是编排 llama-server、Strata、stable-diffusion.cpp、whisper.cpp、vLLM 等 HTTP 推理服务并按需热切换。读取 GGUF 头按架构计算 KV 缓存、GPU offload、MoE 拆分等参数，按实测空闲 VRAM 做加载规划，统一暴露 OpenAI/Anthropic 兼容 API。内置带按人登录的聊天前端，支持网页搜索、图像/视频/3D 生成、TTS、转录与音乐生成；模型可从 Hugging Face 站内搜索下载。fork 自 llama-swap，不再跟随上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按 GGUF 头与架构逐模型自动计算上下文、GPU offload、KV 缓存与 --n-cpu-moe 拆分参数
- 按实测空闲 VRAM 分项预估权重、KV 缓存与计算缓冲的加载规划
- 编排多个推理服务，热切换于单一 OpenAI/Anthropic 兼容 API 之后
- 内置聊天前端：网页搜索、工具调用、图像/视频/3D、TTS/转录、音乐生成

## 适用场景

- 在自家 GPU 上为全家提供私有聊天、图像与语音服务
- 免去为每个 GGUF 模型手写调参配置块
- 多个模型共享一块显存并按需自动切换
- 从 Hugging Face 搜索并下载与显存匹配的量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Quartermaster is an all-in-one local inference platform. Point it at your models folder: it works
> L21: It is a single Go binary and one YAML file. It does not run models itself: it orchestrates the
> L22: inference servers you already trust (llama-server, Strata, stable-diffusion.cpp, whisper.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-11-26 35 → 2026-12-25 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6a5a45773461` · [字段定义](../../DATASET.md)*
