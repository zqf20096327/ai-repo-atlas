# microsoft/rice-irrigation-mapping-s1s2

⭐ 14 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/microsoft/rice-irrigation-mapping-s1s2) · 组织维护

**用 Sentinel-1/2 时序与机器学习分类稻田灌溉与播种方式的框架**

基于 Sentinel-1/2 卫星时序数据训练与推理的分类框架：对稻田地块沿两个维度分类——播种方式（DSR 直播 vs PTR 移栽）与灌溉方式（AWD 间歇灌溉 vs CF 持续淹灌）。支持手工特征、Presto 特征与 Google Satellite Embeddings 三类特征，搭配随机森林与 LightGBM 模型。附带复现论文结果的脚本、县级预测与政府估计的对比可视化、误差分析工具（含混淆矩阵与特征重要性）。训练数据来自印度旁遮普邦 2024 年 Kharif 季，迁移到其他区域需注意作物日历相似性。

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

- 双维度分类：播种方式（DSR/PTR）与灌溉方式（AWD/CF）
- 支持 HC/Presto/Google Satellite Embeddings 三类特征与 RF/LightGBM 模型
- 提供 .joblib 模型 SHA-256 校验机制，防止反序列化攻击
- 内置误差分析与县级预测对比可视化脚本

## 适用场景

- 复现论文中稻田灌溉与播种分类的结果
- 用自己的 Sentinel-1 数据训练并推理灌溉方式分类
- 将模型预测与政府统计估计做区域级对比分析

## 场景标签

`科研工具` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository provides a framework for training and inference for the estimation of rice irrigation methods using 
> L7: We use Sentinel-1 timeseries to classify rice field irrigation along two dimensions:
> L15: The training data is provided by The Nature Conservancy's Promoting Regenerative and No-burn Agriculture (PRANA) pr

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/rice-irrigation-mapping-s1s2 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a8e89988d0ff` · [字段定义](../../DATASET.md)*
