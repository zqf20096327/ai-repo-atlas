# AvilaCarlosDev/polaris-local-ai

⭐ 12 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/AvilaCarlosDev/polaris-local-ai) · [官网](https://avilacarlosdev.com/#proyectos) · 个人维护

**面向 AMD RX 580 8GB 的本地 AI 全栈部署套件**

在 AMD Radeon RX 580（8GB VRAM）加 32GB 内存上运行的本地推理栈：通过 Vulkan/Mesa RADV 驱动绕开 ROCm 对 Polaris 架构的限制，llama.cpp 承载文本与视觉模型，stable-diffusion.cpp 承载图像生成，Whisper 提供转录，统一暴露 OpenAI 兼容端点。提供单个安装脚本（检查 GPU/驱动/RAM/磁盘、安装 systemd 单元）、模型选择器 ia-models，以及面向 OpenCode 与 Hermes Agent 的代理后端引擎。模型权重不含在内；基准数字为实测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RX 580 上经 Vulkan/RADV 运行至 35B MoE 的文本/视觉模型
- 单一 OpenAI 兼容端点，按需换载 9 个文本/视觉 id 与图像生成
- 35B 引擎可切换到 Strata（社区 gfx803 移植）并附实测对比
- 附 hidden-grader 评分的代理任务矩阵与基准文档

## 适用场景

- 在旧款 AMD 显卡上搭建不依赖云端的本地推理服务
- 为 OpenCode/Hermes Agent 提供本地代理后端引擎
- 在低显存条件下运行 35B MoE 模型（借助系统内存）

## 场景标签

`推理引擎` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L12: serves as the inference engine for an AI coding/assistant agent (Hermes Agent).
> L42: through a single OpenAI-compatible endpoint.
> L53: |**Agent**|Backend engine for OpenCode and Hermes Agent, scored on a hidden-grader task matrix|

## 星数曲线

```mermaid
xychart-beta
    title "AvilaCarlosDev/polaris-local-ai 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-18", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 13
    line [6, 7, 10, 11, 12, 12]
```

2026-11-01 6 → 2027-01-02 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `15e4f727d163` · [字段定义](../../DATASET.md)*
