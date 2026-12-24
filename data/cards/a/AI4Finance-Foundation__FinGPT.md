# AI4Finance-Foundation/FinGPT

⭐ 21,852 · Jupyter Notebook · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AI4Finance-Foundation/FinGPT) · [官网](https://fingpt.io) · 组织维护

**开源金融大语言模型项目：面向研究者的金融 LLM 微调与应用**

由 AI4Finance Foundation 维护的金融大语言模型项目，提供在金融新闻、推文等数据上以 LoRA 微调的多任务模型（情感分析、关系抽取、NER、金融问答等），模型与指令微调数据集发布在 Hugging Face。核心机制是轻量化适配：在单张 RTX 3090 上用 LoRA/QLoRA 微调，替代整模型重训；另含 FinGPT-Forecaster 股价走势预测 Demo。限制：Forecaster 目前基于美股 DOW 30 数据，其他市场需自行收集数据并微调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 25.3 天,年发版 1,35 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:OPENAI-API

## 能力要点

- 提供情感分析、关系抽取、NER、金融问答等多任务微调模型与指令数据集
- LoRA/QLoRA 轻量微调，README 给出单张 RTX 3090 上的训练成本数据
- FinGPT-Forecaster 提供下周股价走势预测的 HuggingFace Space Demo
- 声明五层全栈框架：数据源、数据工程、LLM、任务、应用

## 适用场景

- 对金融新闻和推文做情感分析
- 用自己的目标市场数据微调金融 LLM
- 输入 ticker 获取公司分析与下周股价走势预测
- 获取金融领域指令微调数据集训练自己的模型

## 场景标签

`金融量化` `微调` · 领域:学习与行业

## 证据(README 行号)

> L20: FinGPT is committed to democratizing financial intelligence through open-source large language models, empowering r
> L117:  * What's new: **Best trainable and inferable FinGPT for sentiment analysis on a single RTX 3090, which is even be
> L191: ### FinGPT embraces a full-stack framework for FinLLMs with five layers:

## 星数曲线

```mermaid
xychart-beta
    title "AI4Finance-Foundation/FinGPT 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21680 --> 21863
    line [21695, 21713, 21724, 21730, 21732, 21741, 21747, 21752, 21757, 21761, 21767, 21773, 21775, 21794, 21798, 21800, 21809, 21812, 21816, 21818, 21826, 21830, 21835, 21840, 21846, 21848]
```

2026-11-25 21,695 → 2026-12-24 21,848（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `931f548375ab` · [字段定义](../../DATASET.md)*
