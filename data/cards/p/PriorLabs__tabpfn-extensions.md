# PriorLabs/tabpfn-extensions

⭐ 350 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/PriorLabs/tabpfn-extensions) · [官网](https://www.priorlabs.ai) · 组织维护

**TabPFN 表格基础模型的社区扩展集合，供数据科学者使用**

围绕表格数据基础模型 TabPFN 的社区扩展仓库，提供九个扩展：SHAP 可解释性与特征选择、超多类别分类、单调性约束预测、数据生成与离群检测、内部样本嵌入、图像列转 DINOv3 特征、TabEBM 数据增强、统计显著性检验、以 TabPFN 为代理模型的贝叶斯优化。支持本地 PyTorch 后端或云端 API 客户端两种推理方式（embedding 与贝叶斯优化仅限本地）。仓库声明代码为实验性质，API 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个扩展覆盖可解释性、嵌入、数据增强、贝叶斯优化等能力
- 支持本地 tabpfn 包与 tabpfn-client 云 API 两种后端
- 图像列经冻结 DINOv3 转特征后进入 TabPFN
- 提供 Colab 交互笔记本与 examples/ 目录可运行示例

## 适用场景

- 解释表格分类/回归模型的预测结果
- 类别数超过模型检查点上限的分类任务
- 表格数据增强与离群检测
- 以 TabPFN 为代理模型做贝叶斯优化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L36: - **interpretability**: Explain TabPFN predictions with SHAP values and feature selection
> L52: 1. **TabPFN Package** — Full PyTorch implementation for local inference:

## 星数曲线

```mermaid
xychart-beta
    title "PriorLabs/tabpfn-extensions 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 343 --> 351
    line [344, 345, 346, 347, 348, 349, 350, 350]
```

2026-11-21 344 → 2026-12-20 350（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `39cb128215bd` · [字段定义](../../DATASET.md)*
