# Hearmeman24/Magi2-ComfyUI-HmAI

⭐ 10 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI) · 个人维护

**单卡运行 482B 音视频模型 MAGI-2 的 ComfyUI 节点包**

作为 ComfyUI 自定义节点，在单张 GPU 上加载运行 Sand AI 的 482B 音视频生成模型 MAGI-2，提供文生视频与图生视频工作流。核心机制包括 INT8 融合内核、专家权重预取与 INT4-ConvRot 量化权重。内存方面专家权重占 219 GiB，先占满显存再使用内存，剩余部分每步从磁盘读取，因此内存容量决定速度。仅支持 INT4-ConvRot 权重，以 MAGI Model Community License v1.0 发布，限非商业用途，处于 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 在单张 GPU 上运行 482B 的 MAGI-2 音视频模型
- INT8 融合内核与专家权重预取的加速实现
- 提供文生视频与图生视频示例工作流
- 自动管理显存/内存分配，可手动覆盖 vram_gb/ram_gb

## 适用场景

- 在 ComfyUI 中生成带音频的视频片段
- 用单张消费级或工作站 GPU 运行大参数量视频模型
- 从文本或图片生成 480p 视频片段

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: Runs MAGI-2, Sand AI's 482B audio-video model, on one GPU, 1.8 to 2.3 times as fast as the best code we found (Decem
> L63: Restart ComfyUI and open a workflow from `example_workflows`: text to video or image to video, both 480p. The first

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/Magi2-ComfyUI-HmAI 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 6, 9, 9]
```

2026-12-30 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `86346b6adb3c` · [字段定义](../../DATASET.md)*
