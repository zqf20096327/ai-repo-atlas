# Tencent-Hunyuan/MovieRoll

⭐ 837 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://tencent-hunyuan.github.io/MovieRoll/) · 组织维护 · 中文 README

**长时序视频生成框架：文/图生视频，支持单/多事件控制**

MovieRoll 是腾讯混元与北京大学等机构发布的长时序视频生成框架，包含从 Base 到少步 Distilled 的模型体系，支持文生视频（T2V）与图生视频（I2V）。训练侧采用窗口教师强制、ODE 初始化与 CuLT-DMD；推理侧通过联合窗口去噪、分层 KV 缓存与缓存重计算支持持续滚动生成，并支持按事件序列的多提示词控制。提供消费级 GPU 的显存分档（12 GB 起）、流式播放、SGLang Diffusion 与 vLLM-Omni 后端集成，附带面向 coding agent 的技能文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Base（50 步 AnnealCFG）与 Distilled（5 步无 CFG）双模型体系，均含 T2V/I2V 权重
- 分层 KV 缓存与联合窗口去噪支持长时序滚动生成与多事件提示词序列
- 消费级 GPU 支持：12 GB+ 显存运行 Distilled 模型，--vram-mode 自动分档与注意力后端自动回退
- 提供 agent/SKILL.md 技能目录及 SGLang、vLLM-Omni 后端接入文档

## 适用场景

- 从单条提示词生成最长约 1 分钟的 480p 视频
- 按事件提示词序列编排多段情节的视频
- 在 RTX 4070 Ti 等消费级显卡上进行低显存推理
- 通过 SGLang/vLLM-Omni 后端部署推理服务

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L46: MovieRoll is a systematic framework for rolling out long-form videos, from a supervised Base model to a few-step Di
> L50: - **Single- and multi-event control:** generate from one prompt or an ordered sequence of event prompts, with relea
> L163: python generate_movieroll.py \

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/MovieRoll 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 911
    line [88, 111, 157, 196, 271, 324, 366, 396, 407, 431, 447, 484, 514, 542, 585, 613, 635, 664, 714, 718, 724, 745, 758, 786, 804, 837]
```

2026-11-19 88 → 2026-12-18 837（+749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `73ce8b81f081` · [字段定义](../../DATASET.md)*
