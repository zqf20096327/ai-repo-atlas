# senbonai/senbonzakura

⭐ 16 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/senbonai/senbonzakura) · [官网](https://www.senbon.dev) · 组织维护

**测量开放权重模型拒绝行为的开源评测引擎**

Senbonzakura 是一个开源引擎，用于测量开放权重模型对请求的拒绝频率，并记录每项数字的完整实验条件（模型与版本、提示集、生成预算、拒绝判定规则），使结果可复查。引擎对模型自身给出的拒答与遵答提示进行区分度评分（AUC），并定位该行为在模型中的位置。发布内容包括两次已留档的测量运行（Qwen3-0.6B/1.7B）与 5 个 abliterated 模型评测集（每集 4,504 条提示）。应用形态尚未发布，只能从源码检出运行引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 测量模型拒绝行为并以 AUC 区分拒答与遵答提示集
- 每个数字附带模型版本、提示集、生成预算与拒绝判定规则
- 已发布两次测量运行留档于 evidence/ 目录
- 在 Hugging Face 发布 5 个 abliterated 模型

## 适用场景

- 复现或复核已发布的模型拒绝行为测量数字
- 评估模型在特定提示集上的拒绝频率与条件
- 了解 abliteration 技术下模型行为的测量方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: An open engine that measures how often an open weight model refuses a request, and shows every condition behind the 
> L15:  Give a model prompts it refuses and prompts it answers. The engine scores how well the model's own signals tell th
> L17:  Every figure is saved with the conditions it was taken under: the model and its revision, the prompts, the generat

## 星数曲线

```mermaid
xychart-beta
    title "senbonai/senbonzakura 星数(近 2 点)"
    x-axis ["2026-12-20", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-20 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `34c5b162f64c` · [字段定义](../../DATASET.md)*
