# prassanna-ravishankar/cookiecutter-modern-ml

⭐ 10 · Python · 推送 2026-11-29 · [GitHub](https://github.com/prassanna-ravishankar/cookiecutter-modern-ml) · 个人维护

**面向 NLP/语音/视觉项目的机器学习工程脚手架模板**

一个 cookiecutter/cruft 项目模板：用户选择模态（NLP 文本分类、语音 ASR/TTS、视觉图像分类）后生成完整 ML 工程，内置 uv 依赖管理、Pydantic 类型安全配置、Hugging Face Transformers 训练、本地 Accelerate 或云端 SkyPilot 训练、LitServe 推理服务、pytest 测试与 CI 工作流。按 MPS/CUDA/CPU 自动调整批大小与精度。目标用户是做 NLP/语音/视觉建模的研究者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NLP（DistilBERT）、语音（Whisper/CSM）、视觉（ViT）三种模态的预配置模板
- 本地 Accelerate 与云端 SkyPilot（AWS/GCP/Azure）两条训练路径
- 按 Mac MPS/CUDA/CPU 自动优化批大小与精度
- 内置 LitServe 服务、uv 依赖管理与类型安全配置

## 适用场景

- 快速生成带训练/测试/CI 的 NLP 或视觉项目骨架
- 在 Apple Silicon 上开发并按设备自动调参训练模型
- 用 SkyPilot 把训练任务部署到云端竞价实例

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: 🚀 A modality-aware, end-to-end template for modern machine learning projects covering **NLP**, **Speech**, and **Vis
> L15: - **☁️ Local & Cloud Training**: Seamless training with Hugging Face Accelerate locally or SkyPilot in the cloud

## 星数曲线

```mermaid
xychart-beta
    title "prassanna-ravishankar/cookiecutter-modern-ml 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d9ad447d3cd2` · [字段定义](../../DATASET.md)*
