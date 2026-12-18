# TongmingLAIC/awesome-llm4infra

⭐ 3 · Python · 推送 2026-11-03 · [GitHub](https://github.com/TongmingLAIC/awesome-llm4infra) · 个人维护

**LLM/Agent 优化机器学习基础设施的论文与报告清单**

一份按收录规则筛选的 awesome 清单，收录以 LLM 或 LLM-based agent 优化端到端机器学习基础设施的论文与报告，分为推理服务、训练、编译器、基准测试、通用方法五个栏目，共 45 条条目。每条给出作者、时间、arXiv/GitHub 链接及原文自报的结果数字，并注明各条目实验设置不同、数字不可跨条比较。范围规则明确排除单 kernel 优化与不含 LLM 在环的 ML 系统，接受 PR 贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 serving/训练/编译器/基准/通用方法五个栏目组织 45 条条目
- 每条附作者自报结果并声明数字跨条目不可比
- 提供收录/排除范围规则与 CONTRIBUTING 贡献入口
- 含最近收录时间线与相关清单链接

## 适用场景

- 调研用 LLM agent 优化推理服务与训练框架的研究进展
- 为 MLSys 方向论文选题寻找相关工作和基准
- 跟踪各厂商 agent 驱动基础设施优化的公开报告

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: Awesome LLM4Infra: LLMs and agents that optimize ML infrastructure end to end
> L5: Papers and reports in which **LLMs and LLM-based agents optimize machine-learning infrastructure end to end**:
> L22: ✅ **Included:** an LLM or an LLM-based agent does the optimizing, and the thing optimized or evaluated sits above a

## 星数曲线

```mermaid
xychart-beta
    title "TongmingLAIC/awesome-llm4infra 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `91b29748254a` · [字段定义](../../DATASET.md)*
