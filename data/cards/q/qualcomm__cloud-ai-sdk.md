# qualcomm/cloud-ai-sdk

⭐ 87 · Jupyter Notebook · NOASSERTION · 推送 2026-11-10 · [GitHub](https://github.com/qualcomm/cloud-ai-sdk) · [官网](https://quic.github.io/cloud-ai-sdk-pages/latest/) · 组织维护

**面向高通 Cloud AI 加速器的模型编译、推理与服务开发资源库**

高通 Cloud AI 平台的开发者资源仓库，包含模型 recipes、教程、推理示例与工具：qaic_models 提供视觉与语音合成模型的导出、编译、运行及 Triton 服务化流程；附带 vLLM 容器运行 LLM、Docker Compose 运行 Stable Diffusion 的工作流，以及基准测试、设备配置工具和面向编码 agent 的技能工作流。目标用户是在 Qualcomm Cloud AI 加速器上部署模型的开发者；仓库本身不含模型文件，仅提供 BSD 3-clause 许可的文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- qaic_models 可安装包：视觉与语音模型的导出、编译、运行与 Triton 服务化
- vLLM 容器在 Cloud AI 设备上运行 LLM 的工作流
- Docker Compose 完成四个 Stable Diffusion recipes 的导出、编译与推理
- 面向编码 agent 的模型导入、编译、调优与部署技能

## 适用场景

- 在高通 Cloud AI 加速器上编译并部署 YOLO 等视觉模型
- 通过 vLLM 容器对 Llama 等 LLM 提供推理服务
- 用 Docker Compose 运行文本生成图像的推理流程
- 对模型做性能调优与性能剖析

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Model recipes, tutorials, inference samples, and tools for developing on Qualcomm Cloud AI accelerators.
> L13: |`qaic_models`|Installable recipes for vision and text-to-speech: export, compile, run, and serve with Triton where
> L18: |Agent skills|Reusable workflows for model onboarding, compilation, performance tuning, and serving with coding age

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/cloud-ai-sdk 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-16", "2026-12-09"]
    y-axis "stars" 84 --> 88
    line [85, 86, 87, 87]
```

2026-11-10 85 → 2026-12-09 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `318ea692d74f` · [字段定义](../../DATASET.md)*
