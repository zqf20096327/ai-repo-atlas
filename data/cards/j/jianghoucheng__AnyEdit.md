# jianghoucheng/AnyEdit

⭐ 50 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jianghoucheng/AnyEdit) · 个人维护

**面向研究者的 LLM 知识编辑方法实现（ICML 2025）**

ICML 2025 论文 AnyEdit 的配套代码：将长篇知识拆分为顺序片段并迭代编辑每个片段的关键 token 的自回归编辑范式，理论上基于互信息的链式法则，并作为即插即用框架使现有编辑方法支持任意长度与格式的知识更新。仓库提供论文实验的复现入口：数据集（UnKE、AKEW）下载组织说明、Llama3-8B-Instruct 的编辑评估命令与结果汇总脚本、图表数据与批量运行脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自回归编辑范式：长知识拆分片段并逐片段编辑关键 token
- 即插即用框架，可将现有编辑方法扩展到任意长度与格式知识
- 提供 UnKEBench/AKEW 及自建 EditEverything 数据集的复现流程
- 包含评估、结果汇总、图表生成与批量运行脚本

## 适用场景

- 复现 AnyEdit 论文的实验结果
- 在自己的 LLM 知识编辑研究中对比使用该算法
- 评估现有编辑方法在长篇、多格式知识上的表现

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L2: - Code for [``AnyEdit: Edit Any Knowledge Encoded in Language Models``]
> L4: - In this work, we propose **AnyEdit**, a new autoregressive editing paradigm. It decomposes long-form knowledge int

## 星数曲线

```mermaid
xychart-beta
    title "jianghoucheng/AnyEdit 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-10-18 49 → 2026-12-29 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7c470994f03f` · [字段定义](../../DATASET.md)*
