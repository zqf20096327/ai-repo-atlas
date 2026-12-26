# hekmon/comfyui-openai-api

⭐ 66 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hekmon/comfyui-openai-api) · [官网](https://registry.comfy.org/nodes/openai-api) · 个人维护

**ComfyUI 自定义节点：在工作流中调用任意 OpenAI 兼容 LLM/VLM API**

ComfyUI 自定义节点包，通过 OpenAI 兼容 chat completions API 在工作流中使用语言模型与视觉语言模型。提供 Client、Chat Completion、Options、Trim History、Save/Load Memory、Unload Model 等节点，支持文本与图像输入、节点间历史链与跨队列运行的记忆循环、推理模型的思维回传、请求取消与并行请求，并可让本地服务器卸载模型释放 VRAM。定位为纯客户端，用户需自行准备 OpenAI 兼容服务器；通过 ComfyUI Manager 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容本地服务器（llama.cpp、vLLM、SGLang、Ollama、LM Studio、tabbyAPI 等）与云提供商
- 支持图像批量输入与多轮历史，记忆节点可跨队列构建循环工作流
- Unload Model 节点让本地服务器卸载模型释放 VRAM
- 支持请求取消、并行请求与推理模型思维保留

## 适用场景

- 在 ComfyUI 图像生成工作流中接入 LLM 生成或改写提示词
- 视觉模型对生成图像做点评并循环改进
- 本地 LLM 服务器配合 ComfyUI 使用并管理 VRAM

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: ComfyUI nodes to use language models and vision language models in your workflows, through any OpenAI compatible cha
> L18: This pack is only the client: you need an OpenAI compatible **server**, either a local one with a model downloaded 

## 星数曲线

```mermaid
xychart-beta
    title "hekmon/comfyui-openai-api 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 67
    line [58, 59, 60, 61, 62, 63, 65, 66, 66]
```

2026-11-27 58 → 2026-12-26 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ea060f5fb8ff` · [字段定义](../../DATASET.md)*
