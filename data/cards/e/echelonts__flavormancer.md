# echelonts/flavormancer

⭐ 10 · Python · Apache-2.0 · 推送 2026-07-31 · [GitHub](https://github.com/echelonts/flavormancer) · [官网](https://flavormancer.echelonts.net) · 个人维护

**为食品/饮料/香精研发提供本地部署的分子风味预测**

从分子的常见名/IUPAC名或SMILES输入预测味觉、香气、口感、理化行为、安全性标记，并支持替代分子与结构近邻搜索。包含6个味觉头、172个香气头、5个口感头与12个Tox21安全性头，每个模型头发布阈值与out-of-fold精度，输出按computed/trained/rule等置信度分层标注。架构为Python离线训练（RDKit/scikit-learn）导出ONNX，.NET运行时服务，React前端，PostgreSQL+pgvector存储，Docker Compose部署。安全相关输出仅为提示性标记，不构成安全判定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 195个训练头（6味觉+172香气+5口感+12安全），各发布精度指标
- 全部本地部署运行，数据不出用户网络
- 输出按来源分层置信度标注（computed/trained/rule/estimate/lookup）
- 基于8,869个公开数据集分子的风味空间地图与替代搜索

## 适用场景

- 为候选香料分子在防火墙内做味觉与香气筛查
- 配方研发中寻找风味匹配或结构相似的替代分子
- 食品/饮料/香精企业对保密分子做本地预测

## 场景标签

 · 领域:食品/香精研发工具

## 证据(README 行号)

> L10: On-prem flavor prediction from chemical structure — **taste _and_ aroma, physicochemical
> L12: Enter a **common or IUPAC name** (or a SMILES) and get a single, honest flavor read,
> L151: - **Prediction, not lookup.** The trained models read a molecule from its *structure*,

## 星数曲线

```mermaid
xychart-beta
    title "echelonts/flavormancer 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fdf723a6d63d` · [字段定义](../../DATASET.md)*
