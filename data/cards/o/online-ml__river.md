# online-ml/river

⭐ 6,168 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/online-ml/river) · [官网](https://riverml.xyz) · 组织维护

**面向开发者的 Python 流式数据在线机器学习库**

River 是一个用于流式数据在线机器学习的 Python 库，由 creme 与 scikit-multiflow 合并而来。核心接口为 learn_one/predict_one，逐样本交替进行预测与模型更新并跟踪性能指标；提供线性模型、树/随机森林、异常检测、漂移检测、聚类、时间序列预测、推荐系统等在线算法族，以及特征提取、统计指标、流水线等工具。核心接口无 pandas 依赖，mini-batch 接口基于 pandas 且为可选。需 Python 3.11 以上，面向需要在流式/事件驱动场景下增量学习的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 learn_one/predict_one 的逐样本在线学习接口
- 覆盖线性模型、树/随机森林、异常检测、漂移检测、聚类、时间序列预测等算法族
- mini-batch 接口基于 pandas 且为可选（river[pandas]）
- Linux/macOS/Windows 提供 wheel，一般无需从源码构建

## 适用场景

- 对持续到达的流式数据逐样本训练和预测模型
- 需要模型对概念漂移保持鲁棒的场景
- 构建事件驱动的、贴近生产环境的增量学习流程

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L31:  River is a Python library for online machine learning. It aims to be the most user-friendly library for doing mach
> L44: Now let's run the model on the dataset in a streaming fashion. We sequentially interleave predictions and model upd

## 星数曲线

```mermaid
xychart-beta
    title "online-ml/river 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 6144 --> 6182
    line [6158, 6162, 6164, 6166, 6167, 6169, 6170, 6174, 6176, 6179, 6150, 6147, 6149, 6150, 6152, 6150, 6151, 6152, 6153, 6155, 6168]
```

2026-12-01 6,158 → 2026-12-31 6,168（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `246fc5a66466` · [字段定义](../../DATASET.md)*
