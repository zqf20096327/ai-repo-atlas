# Tencent-Hunyuan/MovieRoll

⭐ 1,336 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://tencent-hunyuan.github.io/MovieRoll/) · 组织维护 · 中文 README

**长视频生成框架：单/多事件控制的文生视频与图生视频模型**

腾讯混元与北大的长视频生成框架，提供 Base 与少步数 Distilled 两类模型，支持文生视频（T2V）与图生视频（I2V）及有序多事件提示序列控制。通过窗口化训练、层级 KV 缓存、CuLT-DMD 蒸馏与 AnnealCFG 降低长程生成退化。Distilled 版经 INT8、SpargeAttn、流式 VAE 等优化后支持 8 GB 显存消费级 GPU 生成 1 分钟视频，支持 SGLang 与 vLLM-Omni 部署，并提供面向编码 Agent 的技能文件夹。权重托管在 Hugging Face 与 ModelScope，需接受门控访问条件。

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

- T2V 与 I2V 检查点，支持单提示或多事件提示序列生成
- 层级 KV 缓存与窗口去噪支持连续长视频滚动生成
- MovieRoll-Distilled 支持 8 GB+ 显存消费级 GPU（RTX 5090/4090/4070 Ti 等）
- 提供 agent/ 技能文件夹供编码 Agent 阅读并执行推理、训练、移植任务

## 适用场景

- 从一个或有序多个事件提示生成 1 分钟左右的长视频
- 在 8–32 GB 显存的单卡上运行 480p 视频生成
- 用 SGLang Diffusion 或 vLLM-Omni 部署推理服务
- 让编码 Agent 依据 SKILL.md 代为运行推理或移植方法

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L47: MovieRoll is a systematic framework for rolling out long-form videos, from a supervised Base model to a few-step Di
> L51: - **Single- and multi-event control:** generate from one prompt or an ordered sequence of event prompts, with relea
> L40: - [x] Support consumer GPUs (RTX 5090 / 4090 / 4070 Ti and **8 GB+ VRAM** GPUs for `MovieRoll-Distilled`, including

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/MovieRoll 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 440 --> 1333
    line [514, 542, 585, 613, 635, 664, 714, 718, 724, 745, 758, 786, 804, 837, 861, 878, 908, 938, 958, 986, 999, 1016, 1024, 1038, 1181, 1259, 1259]
```

2026-12-03 514 → 2027-01-02 1,259（+745）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b6a4887bb1c` · [字段定义](../../DATASET.md)*
