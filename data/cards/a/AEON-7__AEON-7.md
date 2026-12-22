# AEON-7/AEON-7

⭐ 43 · 推送 2026-12-14 · [GitHub](https://github.com/AEON-7/AEON-7) · [官网](https://huggingface.co/AEON-7) · 个人维护

**NVFP4 量化模型、DGX Spark 部署栈与 AI 媒体工具链的索引主页**

AEON-7 的 GitHub Profile 仓库，本身不承载代码，而是按类别索引该账号的公开发布：NVFP4 量化的 abliterated LLM（Gemma 4、Qwen、Nemotron 系列）、DGX Spark 推理部署栈（vLLM 容器、DFlash/EAGLE 投机解码）、Apple Silicon MLX 构建、实时语音-视觉栈（TTS/ASR 服务器 + Matrix VoIP 桥）以及基于 ComfyUI 的 AI 媒体生成工具链。各子仓库提供 Docker 镜像、部署指南、SKILL.md agent 技能文件与基准数据，权重发布在 Hugging Face，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NVFP4 量化 abliterated 模型权重及配套 vLLM/DFlash 服务容器
- DGX Spark 语音栈：OpenAI 兼容流式 TTS/ASR + Matrix VoIP 桥，端到端约 1 秒响应
- 五个面向 AI agent 的媒体生成仓库（音乐/广播剧/MV/电影/ComfyUI 基座）
- M 系列 Mac 的 MLX 量化构建与 OpenAI 兼容服务器

## 适用场景

- 在 DGX Spark / Blackwell 硬件上查找去审查化的 NVFP4 模型与部署方案
- 搭建本地实时语音 agent（TTS + ASR + VoIP 桥接）
- 用 CLI 与 SKILL.md 让 agent 自动生成音乐、广播剧或视频

## 场景标签

`语音 Agent` `图像生成` `推理引擎` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L19: ## 📑 Contents
> L21: |Section|What you'll find there|
> L22: |---|---|

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/AEON-7 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-16 43 → 2026-12-22 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `834dd8c1cd1e` · [字段定义](../../DATASET.md)*
