# hsilvosa/hsc-mtl-wuxia

⭐ 33 · Python · 推送 2026-12-16 · [GitHub](https://github.com/hsilvosa/hsc-mtl-wuxia) · 个人维护

**武侠小说中译英的 NMT 与 LLM 翻译对比研究（本科论文）**

西班牙拉科鲁尼亚大学本科论文（TFG）的配套代码库，研究武侠/仙侠题材中文网络小说的英译。实现包含三条线：领域平行语料构建与中文分章工具、四个 seq2seq NMT 模型的全量微调流水线、四个开放权重 LLM 的 QLoRA（4-bit NF4）微调与五套结构化提示模板；另提供 SacreBLEU/COMET 等指标评估脚本。原始语料因版权限制不入库，需用户自备合法文本；微调后权重发布在 Hugging Face，并托管在线翻译 Demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时覆盖 NMT 全量微调与 LLM QLoRA（4-bit NF4）两条技术路线
- 五种结构化提示模板（BASE/FANT/LIT/MT/ACAD）与拼音转写指令
- SacreBLEU/chrF/ROUGE-L/METEOR/COMET 多指标评估框架
- 领域微调权重发布于 Hugging Face Collection，附交互翻译 Demo

## 适用场景

- 复现武侠/仙侠领域机器翻译的微调与评估实验
- 研究 LLM 提示工程与上下文学习在文学翻译中的作用
- 搭建中文学术文本的分章与平行语料处理流水线

## 场景标签

`微调` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: This repository (`hsilvosa/hsc-mtl-wuxia`) contains the core codebase, configurations, and thesis documentation for
> L25: Translating Chinese web literature of the *wuxia* and *xianxia* genres into English can be a complex task due to it
> L86: This project investigates domain adaptation across encoder-decoder NMT models and decoder-only LLMs (prompt enginee

## 星数曲线

```mermaid
xychart-beta
    title "hsilvosa/hsc-mtl-wuxia 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-19"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-27 33 → 2026-12-19 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c4fe16eb9b97` · [字段定义](../../DATASET.md)*
