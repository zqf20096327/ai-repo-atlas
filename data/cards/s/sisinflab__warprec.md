# sisinflab/warprec

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sisinflab/warprec) · [官网](https://warprec.readthedocs.io/en/latest/index.html) · 组织维护

**为研究者与工程师提供推荐系统全流程训练评估框架**

基于 PyTorch 的推荐系统框架，覆盖数据读取、过滤切分、模型训练、评估到结果落盘的完整流程，并通过 Ray Serve 以 REST API 提供模型服务。内置 87 个覆盖 8 类范式的推荐模型（协同过滤、上下文感知、序列、知识感知、多模态等），提供 45 个 GPU 加速指标与统计显著性检验（Bonferroni/Holm/FDR 校正）、多种 HPO 策略、可中断续跑机制及 CodeCarbon 碳排放记录。支持 pip、Poetry、Conda 安装；模型服务需安装 serving extra，MCP 工具暴露需 mcp extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 87 个推荐模型，覆盖协同过滤、序列、知识感知、多模态等 8 类范式
- 45 个 GPU 加速评估指标，含逆倾向得分估计与自动统计显著性检验
- 单 GPU 到多节点 Ray 集群的分布式训练与 HPO（Grid/Random/Bayesian/Optuna/BoHB）
- 训练好的模型经 Ray Serve 提供 REST API，并可暴露为 MCP 工具

## 适用场景

- 复现或对比推荐系统论文中的基线模型
- 在大规模数据上做分布式推荐模型训练与超参搜索
- 为推荐实验自动生成带显著性检验的评估报告
- 把训练好的推荐模型部署为在线服务或 Agent 可调用的工具

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L18: WarpRec is a flexible and efficient framework designed for building, training, evaluating, and estimating recommend
> L44: - **87 Built-in Algorithms**: WarpRec ships with 87 state-of-the-art recommendation models spanning 8 paradigms — U
> L52: - **Agentic AI via MCP**: Served models can also be exposed as Model Context Protocol tools on the same server (`se

## 星数曲线

```mermaid
xychart-beta
    title "sisinflab/warprec 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-19", "2026-12-25"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fdc1c993bddc` · [字段定义](../../DATASET.md)*
