# pyc-team/pytorch_concepts

⭐ 352 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/pyc-team/pytorch_concepts) · [官网](https://pytorch-concepts.readthedocs.io/en/latest/) · 组织维护

**面向研究者的 PyTorch 概念可解释深度学习建模库**

PyC 是基于 PyTorch 与 PyTorch Lightning 的库，用于构建内在可解释、因果透明的深度学习模型：模型预测经由人类可解释的概念变量分解，用户可检视预测背后的概念并施加干预来修正或引导模型。提供标注张量、可解释层、概念损失、干预机制、可解释概率图模型原语，以及基于 Hydra 与 WandB 的实验配置接口 Conceptarium。软件处于 Beta 阶段，公开 API 可能随版本变动，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 概念分解预测：模型经由 fever/enlarged heart 等人类可解释概念变量给出预测
- with 块内的概念干预机制（DoIntervention），可修正或引导模型行为
- 四级 API 分层：从低层可解释层到 Conceptarium 无代码实验接口
- 基于 Hydra 与 WandB 的大规模实验配置接口

## 适用场景

- 构建概念瓶颈类可解释模型并端到端训练
- 在医学影像等场景让预测经由可解释概念给出并可干预修正
- 用 Hydra/WandB 配置文件批量运行可解释模型实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16:  PyC is a library built upon PyTorch and PyTorch Lightning to easily implement **interpretable and causally transpa
> L25: Intrinsically interpretable models factor their predictions through **concepts**, i.e., human-interpretable variabl

## 星数曲线

```mermaid
xychart-beta
    title "pyc-team/pytorch_concepts 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2027-01-02"]
    y-axis "stars" 349 --> 353
    line [350, 351, 352, 352]
```

2026-12-04 350 → 2027-01-02 352（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a95cf7df2fd9` · [字段定义](../../DATASET.md)*
