# PKU-YuanGroup/Helios

⭐ 2,322 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PKU-YuanGroup/Helios) · [官网](https://pku-yuangroup.github.io/Helios-Page) · 组织维护 · 中文 README

**14B 实时长视频生成模型：单卡 H100 以 19.5 FPS 生成分钟级视频**

北京大学 YuanGroup 发布的视频生成模型官方实现，提供 Helios-Base/Mid/Distilled 三个权重（均支持文生视频、图生视频、视频到视频与交互式生成）。采用自回归方式按 chunk 生成 33 帧，不依赖 anti-drifting 策略与 KV-cache 等常规加速技术；提供 Group Offloading（约 6GB VRAM）与多 GPU Context Parallelism 推理方案，并有 Diffusers、SGLang-Diffusion、vLLM-Omni、Ascend NPU 的 Day-0 支持。安装需 git clone 源码并从 HuggingFace/ModelScope 下载权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 14B 权重（Base/Mid/Distilled）均支持 T2V/I2V/V2V/Interactive
- 单 H100 端到端推理 19.5 FPS，Ascend NPU 约 10 FPS
- Group Offloading 将 VRAM 需求降至约 6GB，并支持 4 种 Context Parallelism 后端
- Day-0 支持 Diffusers、SGLang-Diffusion、vLLM-Omni 与 Ascend NPU

## 适用场景

- 在单卡上生成长达分钟级的视频
- 从一张图片生成视频（I2V）
- GPU 显存有限时用 Group Offloading 运行推理
- 多 GPU 环境下并行推理加速

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: This repository is the official implementation of Helios, which is a breakthrough video generation model that achie
> L112: Helios uses an autoregressive approach that generates **33 frames per chunk**. For optimal performance, `num_frame
> L146: Helios supports group offloading to significantly reduce VRAM consumption, allowing you to run on GPU with limited

## 星数曲线

```mermaid
xychart-beta
    title "PKU-YuanGroup/Helios 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2286 --> 2325
    line [2289, 2291, 2289, 2290, 2291, 2293, 2299, 2301, 2302, 2304, 2305, 2304, 2306, 2309, 2310, 2311, 2312, 2313, 2317, 2318, 2319, 2321, 2322]
```

2026-11-29 2,289 → 2026-12-28 2,322（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `569f14060e0e` · [字段定义](../../DATASET.md)*
