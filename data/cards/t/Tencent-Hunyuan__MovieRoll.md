# Tencent-Hunyuan/MovieRoll

⭐ 837 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://tencent-hunyuan.github.io/MovieRoll/) · 组织维护 · 中文 README

**长时序视频生成框架：单/多事件控制的文生视频与图生视频**

腾讯混元与北大等发布的长视频生成框架，包含从 Base 到 Distilled 的模型体系：窗口式教师强制训练、ODE 初始化与 CuLT-DMD 蒸馏、分层 KV 缓存与联合窗口去噪支持连续长时生成，支持单提示或多事件序列提示的 T2V/I2V。提供源码安装、权重下载（gated）、消费级 GPU 的 VRAM 自动分层（最低 12 GB）、流式边生成边播放，并附带供编码 agent 使用的 SKILL 文件夹（提示词改写、推理、移植、SGLang/vLLM-Omni 部署）。Gradio 支持与推理效率优化仍在 TODO 中。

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

- Base（50 步 AnnealCFG）与 Distilled（5 步无 CFG）双模型，均支持 T2V 与 I2V
- 消费级 GPU 支持：12 GB+ VRAM 运行 1 分钟 1,441 帧视频，--vram-mode 自动分层
- 多事件控制：--prompt-list/--prompt-csv 按顺序串联多个事件提示
- 内置 agent 技能文件夹（SKILL.md/SKILL_CN.md）覆盖推理、提示词改写、移植与部署

## 适用场景

- 从文本提示生成 1 分钟级长视频
- 给定图像生成延续的动态视频
- 按事件序列编排多段剧情的长视频生成
- 在 12-16 GB 显存的消费级显卡上运行视频生成推理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L42: MovieRoll is a systematic framework for rolling out long-form videos, from a supervised Base model to a few-step Di
> L46: - **Single- and multi-event control:** generate from one prompt or an ordered sequence of event prompts, with relea
> L54: |MovieRoll-Base|T2V (text-to-video), I2V (image-to-video)|480p (arbitrary aspect ratios)|50|AnnealCFG|base|

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/MovieRoll 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 878
    line [55, 88, 111, 157, 196, 271, 324, 366, 396, 407, 431, 447, 484, 514, 542, 585, 613, 635, 664, 714, 718, 724, 745, 758, 786, 804]
```

2026-11-18 55 → 2026-12-17 804（+749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a860958533ac` · [字段定义](../../DATASET.md)*
