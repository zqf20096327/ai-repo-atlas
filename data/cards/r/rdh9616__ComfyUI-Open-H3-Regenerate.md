# rdh9616/ComfyUI-Open-H3-Regenerate

⭐ 56 · Python · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/rdh9616/ComfyUI-Open-H3-Regenerate) · 个人维护

**ComfyUI 节点包：用 NVIDIA Open-H3 在 3 步内重生成视频草稿至高分辨率**

为 ComfyUI 提供的节点与工作流集合，围绕 NVIDIA Open-H3-Regenerate-2K：将低分辨率草稿（H3 768P 渲染或 384P–576P 片段）经潜空间上采样、加噪与 3 步 Euler 精炼，原生输出 768P–4K 视频。包含 LoRA 加载、sigma 网格、草稿预处理、快速 H3 VAE 解码（蒸馏至 24 层）、精炼潜变量存取等节点，以及通过 OpenAI 兼容服务器视觉模型生成 H3 提示词的节点。需自备 ComfyUI 原生 MiniMax H3 支持与多份模型权重，README 给出 72 GB 显卡上的耗时实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 步扩散将 768P 草稿原生重生成至 768P/1080P/2K/4K
- 蒸馏版快速 H3 VAE 解码器，显存约 6.5 GB + 26 KB/latent token
- 精炼潜变量在解码前落盘，解码失败可独立重解码
- Video to H3 Prompt 节点调用 OpenAI 兼容服务器视觉模型自动写提示词

## 适用场景

- 把 LTX、Wan、SANA-Video 等产出的低分辨率草稿提升到 2K/4K 成片
- 从文本提示一步生成 768P 草稿再重生成到 2K
- 解码失败时从已保存的精炼潜变量直接产出最终 MP4

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI nodes and workflows for NVIDIA's **Open-H3-Regenerate-2K**,
> L51: |**LoRA (refiner + Turbo + Sharp)**|Loads NVIDIA's merged Diffusers LoRA (rank 576, FP32) onto ComfyUI's H3. `to_q/

## 星数曲线

```mermaid
xychart-beta
    title "rdh9616/ComfyUI-Open-H3-Regenerate 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02"]
    y-axis "stars" 14 --> 59
    line [17, 30, 35, 37, 44, 46, 49, 50, 51, 53, 54, 55, 56, 56]
```

2026-10-30 17 → 2026-12-02 56（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `31575769a879` · [字段定义](../../DATASET.md)*
