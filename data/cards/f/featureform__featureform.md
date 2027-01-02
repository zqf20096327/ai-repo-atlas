# featureform/featureform

⭐ 1,991 · Go · MPL-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/featureform/featureform) · [官网](https://www.featureform.com) · 组织维护

**把现有数据基础设施编排成特征存储的虚拟特征平台**

Featureform 是一个虚拟特征存储：数据科学家以标准形式定义、管理并提供 ML 模型的特征、标签与训练集，平台本身不执行计算，而是编排组织既有的数据基础设施完成转换与部署。核心机制包括资源元数据注册（名称/变体/血缘/所有者）、不可变资源约束、内置重试编排，以及基于角色的访问控制与审计日志。支持本地文件运行和 Kubernetes 部署，采用 Mozilla Public License 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基础设施无关：编排既有基础设施而非替换，计算下放到原平台
- 特征/标签/训练集的不可变约束与变体、血缘元数据管理
- 内置 RBAC、审计日志与动态服务规则
- 原生 embeddings 支持，支持向量数据库作为推理与训练存储

## 适用场景

- 数据科学团队共享和复用特征与训练集定义
- 把笔记本中的转换与特征定义推送到集中式仓库再部署生产
- 按角色和地区（如 GDPR）对企业数据访问做合规管控
- 对嵌入表做版本化与可靠再生成

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L20: Featureform is a virtual feature store. It enables data scientists to define, manage, and serve their ML model's fe
> L35: **Use your existing data infrastructure.** Featureform does not replace your existing infrastructure. Rather, Featu
> L54: Featureform can be run locally on files or in Kubernetes with your existing infrastructure.

## 星数曲线

```mermaid
xychart-beta
    title "featureform/featureform 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1986 --> 1992
    line [1988, 1987, 1988, 1989, 1990, 1991, 1991]
```

2026-12-06 1,988 → 2027-01-02 1,991（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `995cd572d0d9` · [字段定义](../../DATASET.md)*
