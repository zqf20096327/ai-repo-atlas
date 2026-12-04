# aryanap07/MammoCare

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-10-23 · [GitHub](https://github.com/aryanap07/MammoCare) · 个人维护

**乳腺癌组织病理图像分类的可复现研究工作流（教学原型）**

基于 BreaKHis 数据集的研究仓库，探索机器学习模型区分乳腺组织病理图像良恶性的能力。以 Notebook 01 组织工作流：数据集审计（清单、哈希、元数据检查）、基于文件名分组标识的组分离五折划分、统一预处理（224×224、ImageNet 归一化）、训练三类基线模型（多数类、从零 CNN、冻结骨干的 ImageNet 预训练 ResNet18），并输出图像级与组级指标、混淆矩阵及误分类样本。声明为教学/学术研究原型，明确禁止临床用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 数据集审计清单：文件名、哈希、元数据检查，审计失败阻断训练
- 基于文件名 YEAR-SLIDE_ID 分组代理的组分离五折评估
- 三类基线对比：多数类预测器、从零 CNN、冻结骨干 ResNet18
- 输出 manifest、分区、逐折指标与误分类样本等可审查产物

## 适用场景

- 复现乳腺组织病理良恶性分类的基线实验
- 学习组感知（group-aware）评估协议的设计与局限
- 教学场景下演示可审计的深度学习研究流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L35: MammoCare is a research repository exploring how machine-learning models distinguish **benign** from **malignant** 
> L37: The current notebook covers dataset auditing, group-aware evaluation, and reference baselines. It compares a majori

## 星数曲线

```mermaid
xychart-beta
    title "aryanap07/MammoCare 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c7f12ba2c7f8` · [字段定义](../../DATASET.md)*
