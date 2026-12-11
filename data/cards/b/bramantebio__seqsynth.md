# bramantebio/seqsynth

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/bramantebio/seqsynth) · [官网](https://bramantebio.com/tools/codon-optimizer) · 组织维护

**为合成生物学团队离线预测 DNA 合成难度并做序列问题检查**

纯 Python 库，基于 seqlint 特征对 DNA 构建体输出基因合成风险预测，附带坐标级序列问题检查（极端 GC、Tm、同聚物、G-四链体、发夹、重复等）。运行仅需 seqlint、numpy、pydantic，模型以 121 KB JSON 树集成形式随包分发，无需上传序列或网页登录；提供 TreePath 特征归因、单条与批量预测接口，以及可复现的下载与训练脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线合成筛查：pip install 后在 pipeline/notebook/CI 中运行，无需上传序列
- 纯 Python JSON 树集成模型（160 棵树、121 特征），与原生 XGBoost predict_proba 对齐
- TreePath/Saabas 逐碱基特征归因与坐标级问题 linter（analyze_sequence）
- 提供批量预测接口与可复现的训练/数据下载脚本

## 适用场景

- 合成前在本地流水线中筛查 DNA 构建体的合成难度
- 在 notebook 中解释一条序列哪些区域导致合成风险
- CI 中批量检查序列的 GC、发夹、重复等问题

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: - **Local, offline synthesis screening:** Score DNA constructs for gene-synthesis risk directly in Python pipelines,
> L10: - **Zero heavy ML runtime dependencies:** `pip install seqsynth` requires only `seqlint`, `numpy`, and `pydantic`. 
> L11: - **Explainable down to the base pair:** Combines exact additive TreePath/Saabas log-odds feature attributions (`ba

## 星数曲线

```mermaid
xychart-beta
    title "bramantebio/seqsynth 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d5d7b0e23699` · [字段定义](../../DATASET.md)*
