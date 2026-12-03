# rookiestar28/ComfyUI-LongCat-Avatar

⭐ 47 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/rookiestar28/ComfyUI-LongCat-Avatar) · 个人维护

**将 LongCat Avatar 音频驱动人像视频生成接入 ComfyUI 的自定义节点**

把官方 LongCat Avatar 1.5/1.6 管线适配为 ComfyUI 自定义节点（共 9 个节点），支持 CUDA 推理、Whisper-large-v3 音频条件、蒸馏 LoRA 加载、单/多音频人像生成、.safetensors 单文件与分片 INT8 DiT 权重加载，并对官方 checkpoint 提供有界的自动下载。发行格式为 Registry 或 Git 自定义节点目录（非独立 wheel），提供示例 workflow，另有面向 Apple Silicon 的 macOS-MLX 测试分支。README 明确其验证仅为完成性与基本媒体健全性检查，未声称口型同步或画质指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配 Avatar 1.5 与 1.6 两条官方管线为 ComfyUI 节点
- 支持单音频与多音频（1.5）人像视频生成与 INT8 分片权重
- 可选 comfy_kitchen 预构建 INT8 注意力内核，不满足时回退 SDPA
- 提供 macOS-MLX 分支用于 Apple Silicon 测试

## 适用场景

- 在 ComfyUI 中用一段音频驱动生成人像说话视频
- 用已有工作流编排 Avatar 1.5/1.6 的生成节点
- 在 Apple Silicon 上试用 MLX 推理分支并反馈

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI LongCat Avatar
> L3: This repository adapts the official Avatar 1.5 and Avatar 1.6 pipelines to ComfyUI. It focuses on CUDA inference, Wh
> L99: |Avatar 1.5 multi audio|Supported with `ai2v` only|

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-LongCat-Avatar 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 41 --> 48
    line [43, 42, 43, 44, 45, 46, 47, 47]
```

2026-10-31 43 → 2026-12-03 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d4b9fc2d0c72` · [字段定义](../../DATASET.md)*
