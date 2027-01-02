# lepetitprince716-prog/comfyui-moss-accel

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lepetitprince716-prog/comfyui-moss-accel) · [官网](https://lepetitprince716-prog.github.io/comfyui-moss-accel/) · 个人维护 · 中文 README

**为 ComfyUI 用户提供更少 DiT 前向的 MOSS-Image 生图加速节点**

一组 ComfyUI 自定义节点与工作流，在原始 MOSS-Image 模型文件上减少 DiT 前向次数：Base 提供 17 NFE + Guide LoRA，以及 17/20/24/33 NFE 免训练工作流，并附量化模型上的 LoRA/LoKr 加载节点（MOSSQuantLoRADelivery）与精简版 Qwen3.5-9B 文本编码器加载器。一条命令完成节点、模型与工作流安装，需 ComfyUI 0.46.0+、NVIDIA GPU 与约 20 GB 磁盘。面向在 ComfyUI 中运行 MOSS-Image 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 NFE + Guide LoRA 加速 MOSS-Image-Base，另有多档免训练 NFE 工作流
- 量化模型上的 LoRA/LoKr 投递节点，支持 packed_bf16 与 fast_convrot_bake 合并
- 精简版 W8A16/W4A8/FP8 文本编码器加载器，适配 8–12 GB 显存
- 一条命令安装节点、模型（15.6 GB）与就绪工作流

## 适用场景

- 在 ComfyUI 中用更少步数生成 MOSS-Image 图像
- 在量化模型上叠加 style/character 等 LoRA 适配器
- 低显存 GPU 上加载精简版文本编码器运行工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Run MOSS-Image in ComfyUI with fewer DiT forwards, on the original model files.\
> L6: One command installs the nodes, the models and a ready workflow.
> L16: You need ComfyUI `0.46.0` or newer, an NVIDIA GPU and about 20 GB of free disk space. All files are public.

## 星数曲线

```mermaid
xychart-beta
    title "lepetitprince716-prog/comfyui-moss-accel 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ce2d5aeb5e54` · [字段定义](../../DATASET.md)*
