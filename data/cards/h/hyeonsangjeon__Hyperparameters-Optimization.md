# hyeonsangjeon/Hyperparameters-Optimization

⭐ 17 · Jupyter Notebook · MIT · 推送 2026-12-02 · [GitHub](https://github.com/hyeonsangjeon/Hyperparameters-Optimization) · 个人维护 · 中文 README

**英韩双语 HPO 实验设计教学实验室：等预算多基准对比教程**

以双语 Jupyter 笔记本组织的学习实验室，教授如何设计并评估超参数优化实验：第一章覆盖 Grid/Random/TPE/GP/CMA-ES 等预算对比、Hyperband 剪枝、嵌套 CV 与 SQLite 恢复；第二章为 LLM 解码参数、reasoning_effort 与 LoRA 的多目标 Pareto 搜索。基准结果由 runs.csv 跟踪生成，附 CLI 复现命令、smoke/quick/full 三档运行模式与 CI 笔记本执行校验，另提供供编码 agent 使用的 SKILL.md 检查清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Grid/Random/TPE/GP/CMA-ES 等预算、多 seed、95% CI 对比基准
- LLM 解码/reasoning_effort/LoRA 多目标 Pareto 搜索（NSGA-II、MOTPE）
- 确定性 CPU 离线基准，零 GPU 即可在 CI 中复现
- 附 agent SKILL.md 实验设计检查清单与 CLI 导出

## 适用场景

- 学习如何在等预算条件下公平对比多个优化器
- 复现或扩展表格 ML 与 LLM 超参的基准实验
- 为编码 agent 配置 HPO 实验设计守则

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L14: A reproducible, bilingual tutorial for learning **how to design and evaluate HPO
> L16: multi-objective search — not just how to call optimizer libraries.

## 星数曲线

```mermaid
xychart-beta
    title "hyeonsangjeon/Hyperparameters-Optimization 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2026-12-12 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `02a08bf1f829` · [字段定义](../../DATASET.md)*
