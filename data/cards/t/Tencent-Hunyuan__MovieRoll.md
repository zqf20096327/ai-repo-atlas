# Tencent-Hunyuan/MovieRoll

⭐ 786 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://tencent-hunyuan.github.io/MovieRoll/) · 组织维护 · 中文 README

**长视频生成框架：支持单/多事件控制的 T2V 与 I2V**

腾讯混元与北京大学等发布的开源长视频生成框架，提供 Base 与 5 步蒸馏版模型权重，支持文生视频与图生视频，480p 任意长宽比。机制包括分窗 teacher forcing 训练、层次化 KV 缓存与缓存重计算支撑连续长程生成、CuLT-DMD 蒸馏、AnnealCFG；支持单提示或多事件有序提示序列。可通过 SGLang Diffusion 与 vLLM-Omni 后端部署，附带 agent 技能文件夹辅助运行与提示改写。推理需大显存 GPU（96 GB 可放下完整管线），暂不支持 CPU offload。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Base（50 步 AnnealCFG）与 Distilled（5 步）双版本 T2V/I2V 权重
- 层次化 KV 缓存与分窗去噪支撑长程连续生成
- 单事件与多事件有序提示序列控制（--prompt-list/--prompt-csv）
- 支持 SGLang Diffusion 与 vLLM-Omni 推理后端及 agent 技能

## 适用场景

- 用一段长提示或多段事件序列生成分钟级长视频
- 从一张图片生成延续的视频内容
- 训练侧基于 HunyuanVideo-1.5 做流式 SFT 与蒸馏实验

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L41: MovieRoll is a systematic framework for rolling out long-form videos, from a supervised Base model to a few-step Di
> L44: - **Long-rollout generation:** joint window denoising, hierarchical KV caching, and cache recomputation support con
> L53: |MovieRoll-Base|T2V (text-to-video), I2V (image-to-video)|480p (arbitrary aspect ratios)|50|AnnealCFG|base|

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/MovieRoll 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 859
    line [55, 88, 111, 157, 196, 271, 324, 366, 396, 407, 431, 447, 484, 514, 542, 585, 613, 635, 664, 714, 718, 724, 745, 758, 786]
```

2026-11-18 55 → 2026-12-16 786（+731）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3538dd34fe34` · [字段定义](../../DATASET.md)*
