# vavo/lora-pilot

⭐ 94 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/vavo/lora-pilot) · [官网](https://www.lorapilot.com) · 个人维护

**容器化一体化工作台：从数据集训练 LoRA 并生成图像视频**

将数据准备、模型管理、LoRA 训练与推理生成打包进单个 Docker 容器，以 /workspace 持久化模型、数据集、输出与配置。内置 Kohya SS、AI Toolkit、Diffusion Pipe 三个训练栈与 ComfyUI、InvokeAI 两个推理界面，由 supervisord 编排，ControlPilot 提供服务管理面板，附带 TagPilot 打标、TrainPilot 引导训练、MediaPilot 输出浏览与 models 命令行下载器。支持本地 Docker Compose 或 RunPod 模板部署，也可接入 AI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 个训练模型组（图像 39、视频 14、音频 3、进阶 6），覆盖 FLUX、SD、Wan、HunyuanVideo 等系列
- 集成 Kohya SS / AI Toolkit / Diffusion Pipe 训练栈与 ComfyUI / InvokeAI 推理界面
- /workspace 持久化设计，模型、数据集、输出、配置、日志统一存放
- 内置 models 命令行下载器与 ControlPilot 服务管理面板

## 适用场景

- 把自己的图片数据集训练成 LoRA 并在同一环境里出图对比
- 在单个容器里跑通图像/视频生成模型的数据准备到训练全流程
- 在 RunPod 上租 GPU 快速部署一套训练推理环境
- 集中管理多个 SD 系模型的下载与推理服务

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: > End-to-end Stable Diffusion workspace in one container, with one persistent `/workspace`.
> L17: - **Three proven LoRA trainer stacks** in one place: Kohya SS, AI Toolkit, and Diffusion Pipe (plus TrainPilot for 
> L45: **62 model groups**, including their listed variants, checked against the pinned trainer source on November 23, 202

## 星数曲线

```mermaid
xychart-beta
    title "vavo/lora-pilot 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 88 --> 95
    line [89, 91, 92, 93, 94, 94]
```

2026-11-07 89 → 2026-12-07 94（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `bb60af608558` · [字段定义](../../DATASET.md)*
