# Tencent-Hunyuan/MovieRoll

⭐ 758 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Tencent-Hunyuan/MovieRoll) · [官网](https://tencent-hunyuan.github.io/MovieRoll/) · 组织维护 · 中文 README

**长视频生成框架：支持单/多事件控制的文生视频与图生视频**

腾讯混元与北京大学等发布的长视频生成框架，从监督训练的 Base 模型到少步数蒸馏的 Distilled 模型，训练与推理设计协同降低长序列生成中的退化。关键机制包括窗口式教师强制训练、ODE 初始化与 CuLT-DMD 蒸馏、联合窗口去噪、层级 KV 缓存与缓存重计算，以及 Base 模型中的 AnnealCFG。提供 T2V 与 I2V 三组权重（480p、任意宽高比），支持单提示词或按顺序多事件提示生成，推理可走原生入口或 SGLang Diffusion / vLLM-Omni 后端，并为编码 Agent 提供任务技能文件夹。当前完整管线需约 96 GB 显存单卡装载，暂不支持 CPU offload，消费级 GPU 支持在 TODO 中。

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

- 单/多事件控制：单提示词或有序事件提示序列生成一个视频
- Base 与少步 Distilled 模型（50 步 AnnealCFG / 5 步无 CFG），T2V 与 I2V 检查点
- 层级 KV 缓存与窗口联合去噪支持长序列滚动生成
- 提供 agent/ 技能文件夹供编码 Agent 执行推理、训练与提示词改写

## 适用场景

- 从单个长提示词生成数百帧连续长视频
- 用有序事件提示序列控制视频中依次发生的内容
- 通过 SGLang Diffusion 或 vLLM-Omni 部署推理服务
- 让编码 Agent 按 SKILL.md 完成推理运行或提示词改写

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L41: MovieRoll is a systematic framework for rolling out long-form videos, from a supervised Base model to a few-step Di
> L45: - **Single- and multi-event control:** generate from one prompt or an ordered sequence of event prompts, with relea
> L142: python generate_movieroll.py \

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/MovieRoll 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 814
    line [55, 88, 111, 157, 196, 271, 324, 366, 396, 407, 431, 447, 484, 514, 542, 585, 613, 635, 664, 714, 718, 724, 745]
```

2026-11-18 55 → 2026-12-14 745（+690）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fe787b32069f` · [字段定义](../../DATASET.md)*
