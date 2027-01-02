# HKUDS/SSLRec

⭐ 572 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/HKUDS/SSLRec) · [官网](https://arxiv.org/abs/2308.05697) · 组织维护

**面向推荐系统研究者的自监督学习推荐框架**

基于 PyTorch 的开源推荐系统研究框架，内置自监督学习增强的推荐模型，覆盖通用协同过滤、序列推荐、多行为推荐、社交推荐、知识图谱增强推荐五类场景。提供统一的数据加载与预处理、统一的训练/验证/测试流程与标准评估协议，支持模块化组合以自定义模型，附超参自动调优等工具函数。面向推荐系统研究者与从业者，以源码加 Python 脚本方式运行（python main.py），无安装包与 Docker 途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖五类推荐场景的自监督模型实现（LightGCN、SimGCL、BERT4Rec、KGRec 等）
- 统一训练/验证/测试流程与标准化数据预处理，支持公平对比
- 模块化架构，支持自定义与组合模块构建模型
- 统一数据读取器与标准评估协议，支持自动超参调优

## 适用场景

- 在公开数据集上复现自监督推荐模型并做公平对比
- 基于框架模块化组件搭建自己的推荐模型
- 在不同推荐场景（序列、社交、知识图谱等）上训练和评估模型

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L14: **SSLRec** is a PyTorch-based open-source deep learning framework for recommender systems enhanced by self-supervis
> L20: Our framework includes various self-supervised learning recommendation algorithms, covering five major categories:
> L43: + 🌟 **Diverse Recommendation Scenarios.** The SSLRec framework is a versatile tool for researchers and practitioner

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/SSLRec 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 571 --> 573
    line [572, 572]
```

2026-12-31 572 → 2027-01-02 572（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8e7116cb2974` · [字段定义](../../DATASET.md)*
