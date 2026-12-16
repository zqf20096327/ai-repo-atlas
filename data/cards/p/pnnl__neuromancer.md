# pnnl/neuromancer

⭐ 1,402 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/pnnl/neuromancer) · [官网](https://pnnl.github.io/neuromancer/) · 组织维护

**科研可微编程库：解参数化约束优化、系统辨识与预测控制**

基于 PyTorch 的可微编程库，面向参数化约束优化、物理信息系统辨识与参数化模型预测控制三类任务。通过符号编程接口将物理方程、领域知识与约束嵌入学习流程，覆盖 L2O/L2M/L2C 方法（NODE、Koopman、SINDy、DPC、神经算子等），提供 Colab 教程与领域示例（建筑能源、电网）。安装通过 pip，文档与教程以 notebooks 形式分发，另附将库内容转换为 RAG LLM 助手语料的脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 符号编程接口嵌入物理方程、领域知识与约束
- 覆盖 NODE、Koopman、SINDy、DPC 及 FNO/DeepONet 等神经算子
- 大量 Google Colab 交互式教程与领域示例
- 提供将库内容转成 RAG LLM 助手的脚本

## 适用场景

- 学习求解参数化约束优化问题
- 为未知动力系统构建数据驱动或物理信息模型
- 学习非线性系统的可微预测控制策略
- 建筑 HVAC 能耗预测与温度控制建模

## 场景标签

`科研工具` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9: is an open-source differentiable programming (DP) library for solving parametric constrained optimization problems,
> L18: * **Learn To Model, Learn To Control, Learn To Optimize**: Our library is built to provide end users a multitude of

## 星数曲线

```mermaid
xychart-beta
    title "pnnl/neuromancer 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1398 --> 1404
    line [1401, 1399, 1400, 1401, 1403, 1402, 1402]
```

2026-11-17 1,401 → 2026-12-16 1,402（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f865edd6c414` · [字段定义](../../DATASET.md)*
