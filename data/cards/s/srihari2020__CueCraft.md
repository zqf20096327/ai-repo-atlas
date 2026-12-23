# srihari2020/CueCraft

⭐ 3 · Python · 推送 2026-11-20 · [GitHub](https://github.com/srihari2020/CueCraft) · [官网](https://huggingface.co/Srihari2020/CueCraft-9B-GGUF) · 个人维护

**本地多模态提示词工程模型：把粗糙想法变成可直接使用的 Master Prompt**

基于 Qwythos-9B（Qwen3.5 系）用 Unsloth 4-bit QLoRA 微调的 9B 模型，面向 Text/Coding、Image（正/负提示词）、Video 单镜头与 Movie 多镜头分镜四类任务生成结构化提示词，按 Persona/Context/Objective 等字段组织输出。以 Q4_K_M GGUF（5.6 GB）发布于 Hugging Face，经 Ollama 注册运行，附带 Streamlit 多会话聊天界面与对话记忆；README 称可在消费级 8 GB VRAM GPU 上以约 41 tok/s 本地运行，并给出对基座模型的基准对比数据。训练数据为 520 条合成样例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类提示词路由：[TEXT]/[IMAGE]/[VIDEO]/[MOVIE] 分离输出
- 以 Q4_K_M GGUF（5.6 GB）发布，经 Ollama 本地运行
- Streamlit 多会话 UI，含对话记忆与可折叠推理轨迹
- QLoRA 微调：520 条合成样例，导出合并后量化

## 适用场景

- 为文本/代码任务生成结构化的 Master Prompt
- 生成图像正/负提示词用于绘图模型
- 生成单镜头视频运镜提示与多镜头分镜脚本
- 在 8 GB VRAM 显卡上离线运行提示词工程助手

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **CueCraft** is a fine-tuned 9B local AI Prompt Engineer built to transform rough ideas into high-precision, ready-t
> L27: ### 1. Run via Ollama
> L42: - **Base Model:** `empero-ai/Qwythos-9B-Claude-Mythos-5-1M`

## 星数曲线

```mermaid
xychart-beta
    title "srihari2020/CueCraft 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `b5db64cd4150` · [字段定义](../../DATASET.md)*
