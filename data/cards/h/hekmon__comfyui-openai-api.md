# hekmon/comfyui-openai-api

⭐ 66 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/hekmon/comfyui-openai-api) · [官网](https://registry.comfy.org/nodes/openai-api) · 个人维护

**通过 OpenAI 兼容 API 在 ComfyUI 工作流中调用 LLM/VLM**

一组 ComfyUI 自定义节点，充当 OpenAI 兼容 chat completions API 的客户端，可对接本地服务器（llama.cpp、vLLM、SGLang、Ollama、LM Studio、tabbyAPI 等）或云服务商。节点提供文本与图像输入、跨节点与跨运行的历史链式传递（memory loop）、reasoning 模型的思考内容保留与回传、本地服务器模型卸载释放 VRAM、请求取消与并行请求。仅包含客户端，需用户自备 OpenAI 兼容服务器；通过 ComfyUI Manager 安装并附带示例工作流。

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

- 对接任意 OpenAI 兼容 chat completions 服务器（本地或云端）
- 文本与批量图像输入，支持视觉模型
- Save/Load Memory 节点实现跨排队运行的多轮对话循环工作流
- Unload Model 节点调用本地服务器卸载模型释放 VRAM

## 适用场景

- 在 ComfyUI 图像生成流程前后接入本地 LLM 生成或改写提示词
- 让视觉模型对生成图像进行批注并回传改进下一轮提示
- 用本地服务器（Ollama/LM Studio）在工作流中运行对话并控制显存占用

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI nodes to use language models and vision language models in your workflows, through any OpenAI compatible cha
> L18: This pack is only the client: you need an OpenAI compatible **server**, either a local one with a model downloaded 
> L20: 1. **Install** the pack: search `OpenAI API` in the ComfyUI Manager (see Installation).

## 星数曲线

```mermaid
xychart-beta
    title "hekmon/comfyui-openai-api 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 57 --> 67
    line [58, 59, 60, 61, 62, 63, 65, 66, 66]
```

2026-11-29 58 → 2026-12-28 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e004e374ad6e` · [字段定义](../../DATASET.md)*
