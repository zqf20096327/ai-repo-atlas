# vavo/lora-pilot

⭐ 94 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/vavo/lora-pilot) · [官网](https://www.lorapilot.com) · 个人维护

**给创作者的浏览器端一站式 LoRA 训练与图像/视频生成工作台**

以单个 Docker 容器交付的 Stable Diffusion 全流程工作区：打包数据集打标/准备、模型管理、LoRA 训练（Kohya SS、AI Toolkit、Diffusion Pipe 三套训练栈，覆盖 62 个训练模型组）与推理渲染（ComfyUI、InvokeAI），所有模型、数据集、输出与配置持久化在 /workspace，由 supervisord 编排服务。可部署在自有 GPU 或 RunPod，ControlPilot 面板统一管理服务、日志与模型下载；要求 NVIDIA runtime，容器盘建议 30GB、/workspace 卷至少 100GB。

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

- 三套 LoRA 训练栈（Kohya SS / AI Toolkit / Diffusion Pipe）集成于一个容器
- 62 个训练模型组，覆盖图像、视频与音频模型
- ComfyUI + InvokeAI 渲染，共享模型与持久化输出
- ControlPilot 控制面板与 models/trainpilot/pilot CLI 工具

## 适用场景

- 从图片数据集训练自己的 LoRA 并在 ComfyUI 中对比效果
- 在 RunPod 或本地 GPU 上一键部署 SD 训练与生成环境
- 集中管理 FLUX/SD/Wan/HunyuanVideo 等模型权重与数据集
- 用 Gallery 浏览、打标和整理生成的图像与视频

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: > End-to-end Stable Diffusion workspace in one container, with one persistent `/workspace`.
> L6: LoRA Pilot bundles dataset prep, model management, training, inference, and media workflow into one integrated stack
> L20: - **Full SD lifecycle covered**: dataset tagging/prep, model/dataset management, training, inference tuning, and me

## 星数曲线

```mermaid
xychart-beta
    title "vavo/lora-pilot 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-29", "2026-12-05", "2026-12-17"]
    y-axis "stars" 90 --> 95
    line [91, 92, 93, 94, 94]
```

2026-11-18 91 → 2026-12-17 94（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1916f089190e` · [字段定义](../../DATASET.md)*
