# mostafamo7amed10/flowise-ai-cuda

⭐ 80 · HTML · 推送 2026-12-11 · [GitHub](https://github.com/mostafamo7amed10/flowise-ai-cuda) · 个人维护

**面向 Windows 用户的 CUDA 加速版 Flowise 本地发行包**

面向 Windows 10/11 x64 的 Flowise 发行版，运行本地 WebUI 与 OpenAI 兼容 API 服务器。用户在浏览器画布中连接 LLM、工具、记忆与分支节点，无需编写编排代码即可构建 chatflow 与 agent。通过 GGUF 与 FP8 量化和内存卸载在 8-24 GB NVIDIA GPU 上加载模型，集成 FlashAttention-2 与 SageAttention 加速本地推理；模型、LoRA 与工作流 JSON 以可迁移的便携文件夹组织。README 未给出具体安装命令，仅注明需联网获取应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化画布连接 LLM/工具/记忆/分支节点构建 agent 与 chatflow
- 本地 OpenAI 兼容 API 服务器供应用测试
- GGUF/FP8 量化与内存卸载，面向 8-24 GB NVIDIA GPU
- FlashAttention-2 与 SageAttention 加速注意力内核

## 适用场景

- 在本地 GPU 上运行带 CUDA 加速的 Flowise 工作流
- 为本地模型搭建 OpenAI 兼容接口测试应用
- 不写编排代码构建 AI agent 与聊天流

## 场景标签

`工作流自动化` `图像生成` `推理引擎` `模型量化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Inside the browser studio, builders connect model, tool, memory, and logic nodes into runnable AI agents and chatfl
> L19: - **Visual agent canvas** — Connect LLM, tool, memory, and branching nodes into chatflows and agents without writin
> L20: - **Local API server** — Expose the visual studio and an OpenAI-compatible endpoint for testing applications agains

## 星数曲线

```mermaid
xychart-beta
    title "mostafamo7amed10/flowise-ai-cuda 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-12-10 80 → 2026-12-12 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `80345bd3c172` · [字段定义](../../DATASET.md)*
