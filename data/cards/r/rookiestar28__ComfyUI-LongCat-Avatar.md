# rookiestar28/ComfyUI-LongCat-Avatar

⭐ 53 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/rookiestar28/ComfyUI-LongCat-Avatar) · 个人维护

**把 LongCat Avatar 音频驱动数字人生成接入 ComfyUI 的自定义节点包**

将官方 Avatar 1.5/1.6 管线适配为 ComfyUI 自定义节点，覆盖 Whisper-large-v3 音频条件、蒸馏 LoRA 推理、单/多音频头像视频生成、官方分片与 INT8 DiT 权重加载。提供有界的 DiT 块流式加载与 prefetch、已知官方权重的受限自动下载、常驻模型显存协调等运行时管理。支持九个节点与示例工作流，经 Registry/Git 目录分发；CUDA 推理为主，另提供 macOS-MLX 测试分支。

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

- Avatar 1.5 与 1.6 双版本支持，五种权重加载模式（含 ConvRot INT8 单文件）
- DiT 块流式加载与 CUDA stream prefetch，shard 级释放权重内存
- 受限自动下载官方 checkpoint，含索引/分片/tensor-key 等校验
- Apple Silicon MLX 测试分支（macOS-MLX）

## 适用场景

- 在 ComfyUI 中用一段音频加图片生成口型同步的头像视频
- 多段音频拼接生成分段说话视频
- 在显存受限主机上通过 INT8 权重与块流式加载运行生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: This repository adapts the official Avatar 1.5 and Avatar 1.6 pipelines to ComfyUI. It focuses on CUDA inference, Wh
> L62: A macOS inference branch, `macOS-MLX`, is available for Apple Silicon MLX testing. If you have a suitable Mac, plea
> L76: Generation was observed separately, on a different host, on 2026-11-26: Windows, ComfyUI Core 0.46.0 (frontend pack

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-LongCat-Avatar 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 42 --> 52
    line [43, 44, 45, 46, 47, 49, 50, 51, 51]
```

2026-11-25 43 → 2026-12-24 51（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8f86ad7193e6` · [字段定义](../../DATASET.md)*
