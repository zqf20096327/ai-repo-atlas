# hekmon/comfyui-openai-api

⭐ 60 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/hekmon/comfyui-openai-api) · [官网](https://registry.comfy.org/nodes/openai-api) · 个人维护

**ComfyUI 节点包：在工作流中调用 OpenAI 兼容 API 的 LLM/VLM**

面向 ComfyUI 用户的自定义节点包，通过任意 OpenAI 兼容 chat completions API 在工作流中调用语言模型与视觉语言模型。提供 Client、Chat Completion、Options、Trim History、Save/Load Memory、Unload Model 等节点：支持文本与图像输入、多轮历史链接、跨队列运行的记忆循环、推理模型思维链保留，以及请求取消与并行发送。仅为客户端，需自备 OpenAI 兼容服务端（本地或云）。通过 ComfyUI Manager 安装。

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

- 对接本地服务端（llama.cpp、vLLM、SGLang、Ollama、LM Studio、tabbyAPI）与云端（OpenAI、OpenRouter）
- 图像批量输入与视觉模型对话，历史在节点间链式传递
- Save/Load Memory 节点跨队列运行延续对话，构建循环工作流
- 本地服务端模型卸载以释放 VRAM，提示词缓存用量展示

## 适用场景

- 在 ComfyUI 图像生成流程前后插入 LLM 提示词改写与 VLM 图像评价
- 搭建文字聊天跨次运行记忆的循环工作流
- 用本地 Ollama/LM Studio 服务端免 API key 调用模型

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI nodes to use language models and vision language models in your workflows, through any OpenAI compatible cha
> L18: This pack is only the client: you need an OpenAI compatible **server**, either a local one with a model downloaded 

## 星数曲线

```mermaid
xychart-beta
    title "hekmon/comfyui-openai-api 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 51 --> 61
    line [54, 55, 52, 55, 56, 57, 58, 59, 60]
```

2026-11-01 54 → 2026-12-04 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f8bfcca06355` · [字段定义](../../DATASET.md)*
