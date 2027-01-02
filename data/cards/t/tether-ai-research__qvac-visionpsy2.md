# tether-ai-research/qvac-visionpsy2

⭐ 49 · Shell · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/tether-ai-research/qvac-visionpsy2) · 组织维护

**QVAC VisionPsy2 端侧 VLM 的官方推理与部署代码库**

提供 VisionPsy2 两个小型视觉语言模型（490M/850M，从 Qwen3.5-0.8B 微调/剪枝而来）的官方推理与部署代码：同一组权重可在 Transformers、vLLM、llama.cpp 原生运行，无需自定义建模代码；GGUF 量化版本（含多种量化档与 mmproj 视觉投影器）可在 QVAC SDK 上于手机、笔记本、桌面端离线推理。仓库含四个能力域共 26 个基准的评测脚本与复现路径（eval/），及手机端速度实测说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个运行时（Transformers/vLLM/llama.cpp/QVAC SDK）的示例脚本，默认 850M、可切 490M
- GGUF 多量化档（q4_k_m-imat 默认）+ Q8_0 视觉投影器，可在手机端离线运行
- 26 个公开基准的评测分数表与 VLMEvalKit 复现路径（eval/）
- 模型以 safetensors 与 GGUF 两种格式发布于 Hugging Face Hub

## 适用场景

- 在手机或笔记本上离线运行小型 VLM 做文档/收据识别与图像问答
- 用 vLLM 部署 OpenAI 兼容 API 做高吞吐推理服务
- 复现模型卡上的基准评测分数
- 在 QVAC SDK 中集成完全本地化的视觉问答能力

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L21: VisionPsy2 takes one or more images and a text prompt and answers in text. The 850M model has the
> L155: This repository shows how to **run inference** with VisionPsy2 in Transformers, vLLM and llama.cpp,
> L163: |📱 **QVAC SDK**|Private on-device apps (phones, laptops, desktops)|`GGUF`|snippet below|

## 星数曲线

```mermaid
xychart-beta
    title "tether-ai-research/qvac-visionpsy2 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 53
    line [7, 11, 13, 31, 35, 40, 42, 43, 44, 46, 48, 49, 49]
```

2026-12-04 7 → 2027-01-02 49（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `559557c59fb2` · [字段定义](../../DATASET.md)*
