# MMAC-Framework/Awesome-MLLM-MSA

⭐ 4 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MMAC-Framework/Awesome-MLLM-MSA) · [官网](https://mmac-framework.github.io/Awesome-MLLM-MSA/) · 组织维护

**面向研究者的 LLM/MLLM 多模态情感分析论文与基准审计清单**

以机器可读格式收录 2022 年后 LLM/MLLM 多模态情感分析（MSA/MABSA）的论文、基准与数据集，按 C1–C9 四阶段分类组织，含验证等级与来源链接。核心机制是协议分离的排行榜：按对齐设置、Has-0/Non-0 指标、种子策略分表呈现 CMU-MOSI/MOSEI、CH-SIMS、Twitter-2015/2017 等数据集结果，缺失字段保持 N/A 不做推断，并单列语言捷径、缺失模态等失败模式与诊断基准。面向从事多模态情感分析研究的科研人员，提供阅读路径与评估协议指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协议分离排行榜：Has-0/Non-0、对齐设置、种子策略分表呈现，不合并为单一榜单
- 每条记录携带验证等级与来源表引用，缺失值保留 N/A 不插补
- 失败模式独立记录：语言捷径、情感幻觉、缺失模态、评测污染
- 单列模态内缺失基准（SemMSA）与语言捷径诊断基准（MR-Bench-H）

## 适用场景

- 查找 2022 后 LLM/MLM 多模态情感分析论文并按类别阅读
- 在不同评测协议下核对 CMU-MOSI/MOSEI 与 CH-SIMS 基准数字
- 了解语言捷径与缺失模态等失败模式的研究现状

## 场景标签

`模型评测` `精选清单` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L1: Awesome-MLLM-MSA — protocol-audited papers, benchmarks and radar for multimodal sentiment analysis
> L12: **A protocol-audited, machine-readable map of LLM- and MLLM-driven multimodal sentiment analysis.**
> L26: This is a modern continuation of `thuiar/AWESOME-MSA` and complement to `thuiar/MMSA`. The earlier repositories rem
> L47: These snapshots are intentionally narrow. Each table states the task, metric family, alignment, Acc-2/F1 protocol, 

## 星数曲线

```mermaid
xychart-beta
    title "MMAC-Framework/Awesome-MLLM-MSA 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a3d0f93bffd` · [字段定义](../../DATASET.md)*
