# BitGeek29/spell-talker

⭐ 5 · Jupyter Notebook · 推送 2026-12-12 · [GitHub](https://github.com/BitGeek29/spell-talker) · [官网](https://bitgeek29.github.io/spell-talker/) · 个人维护

**轻量语言模型 spell-talker 的训练与推理管线**

spell-talker 是一个面向推理与任务理解的轻量语言模型项目，README 提供其训练与推理管线，并发布了三个模型版本：42M Dense、117M-A67M MoE、20M Looped，均以 PyTorch 实现并发布在 Hugging Face。项目附基准测试结果（Dense vs MoE vs Loop），提供 JSON 结果文件与浏览器页面供用户自行复现验证，并有 Medium 与 DEV 上的架构拆解与训练过程文章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供三个模型变体：42M Dense、117M-A67M MoE、20M Looped
- 模型发布于 Hugging Face，基于 PyTorch，使用 safetensors 格式
- 提供基准测试结果文件与浏览器对比页面，可自行复现验证
- 附 Medium 与 DEV 上的架构与训练过程文章

## 适用场景

- 自行下载基准结果 JSON 并在浏览器中对比 Dense 与 MoE 模型表现
- 在 Hugging Face 上获取并运行 spell-talker 模型
- 参考文章了解在 4 GB 笔记本 GPU 上从零构建三种 LLM 架构的过程

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L2: Training and inference pipeline for spell-talker, a lightweight language model for reasoning and task comprehension
> L45: ### Spell-Talker 117M-A67M (MoE)

## 星数曲线

```mermaid
xychart-beta
    title "BitGeek29/spell-talker 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-13 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `47ad5b9ab776` · [字段定义](../../DATASET.md)*
