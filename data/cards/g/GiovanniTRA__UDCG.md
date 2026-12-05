# GiovanniTRA/UDCG

⭐ 16 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/GiovanniTRA/UDCG) · [官网](https://arxiv.org/abs/2510.21440) · 组织维护

**EACL 2026 论文 UDCG 检索评测指标的官方代码与数据**

论文 "Redefining Retrieval in the Era of LLMs"（EACL 2026）的官方代码库，实现 UDCG（Utility and Distraction-aware Cumulative Gain）指标，用于评估一组文档段落对语言模型回答问题的上下文质量。流程分两步：先测量模型面对每个段落时的弃答概率（NO-RESPONSE），再结合人工标注或 LLM-as-a-judge 的相关性标签计算 UDCG 分数。需 Python 3.11、PyTorch、Transformers，推荐配备 CUDA GPU，通过 git clone 后 pip 安装依赖运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算弃答概率（no_res_prob）作为段落效用信号
- 结合相关性标签与效用分数输出 UDCG 指标
- 支持任意带 chat template 的 Hugging Face causal LM
- 提供 JSON 输入/输出格式与两步式流水线脚本

## 适用场景

- 为 RAG 场景量化评估检索到的段落上下文质量
- 对比不同模型对干扰性段落（distractor）的敏感度
- 论文复现与检索评测方法研究

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L9: It contains the code to compute UDCG (Utility and Distraction-aware Cumulative Gain), the metric proposed in the pap
> L42: ### 1. Compute Abstention Scores
> L62: Then, combine relevance labels (we assume you have already collected passage relevance either through human evaluat

## 星数曲线

```mermaid
xychart-beta
    title "GiovanniTRA/UDCG 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-12-05"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-10-18 16 → 2026-12-05 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e24a36d61d83` · [字段定义](../../DATASET.md)*
