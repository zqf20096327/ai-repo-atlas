# killthefullmoon/PhyX

⭐ 55 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/killthefullmoon/PhyX) · [官网](https://phyx-bench.github.io/) · 组织维护 · 中文 README

**评测多模态模型物理推理能力的 3,000 题基准**

PhyX 提供一个大规模多模态物理推理基准，包含 testmini（1,000 题）与 test（3,000 题）两个子集，覆盖力学、电磁学、热力学、光学、波/声学、近代物理 6 个领域、25 个子领域、6 种推理类型，每题配套图像并可转换为纯文本版本（OE/MC 多种变体）。使用者可通过 VLMEvalKit 或 lmms-eval 运行评测，也可使用仓库内基于 VLMEvalKit 的评测代码；评分支持规则匹配（免费）与 DeepSeek-V3 LLM-as-judge（需 API key）。数据来源于公开网络资源与教科书，数据来源声明存在已知缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,000 道多模态物理题，6 领域/25 子领域/6 推理类型，含 1,000 题 testmini 子集
- 每个子集提供 12 种文件版本（OE/MC、全文/精简/去图像等），适配多模态与纯文本模型
- 被 VLMEvalKit 与 lmms-eval 官方支持；LLM-as-judge 协议与规则判分两种评分方式

## 适用场景

- 评测自己的多模态模型在物理推理任务上的表现
- 用纯文本变体版本评估 LLM 的物理推理能力
- 按推理类型与物理子领域分析模型薄弱环节

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L37: PhyX is the first large-scale benchmark specifically designed to assess models' ability in physical reasoning throu
> L39: PhyX includes 3,000 meticulously collected multimodal questions, covering 6 reasoning types across 25 sub-domains a
> L64: PhyX contains two subsets: `testmini` (1,000 questions) and `test` (3,000 questions). Each subset includes 12 versi

## 星数曲线

```mermaid
xychart-beta
    title "killthefullmoon/PhyX 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-11-23 55 → 2026-12-22 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df0ec3b02cd8` · [字段定义](../../DATASET.md)*
