# Flood-Lab/HydroTuring

⭐ 42 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Flood-Lab/HydroTuring) · [官网](https://flood-lab.github.io/HydroTuring/) · 组织维护 · 中文 README

**检验 AI 水文模型是否守恒质量/能量/动量的基准套件**

面向 AI 水文模型的物理守恒基准：模型通过 /io 契约接入后，45 个探针（质量 30、能量 7、动量 8）检验水量平衡、能量平衡与汇流是否守恒，全部探针通过才给出 PASS 判定。仓库内置故意违反守恒的破损模型作为探针的验收门（每个探针须通过精确守恒参考模型并捕获对应破损模型才被合并）。社区可提交探针或模型提案，合并一个探针或 5 个被接受模型可成为论文共同作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个守恒探针覆盖质量、能量、动量三类守恒律
- 内置 reference_cheater 等破损模型作为探针验收基准
- 模型经由 /io 契约接入，要求报告绝对储存状态
- 开放探针与模型提案，合并贡献可获论文共同作者署名

## 适用场景

- 评估自己的 AI 水文模型是否满足水量与能量守恒
- 提交新的物理守恒探针加入基准
- 为论文研究提供经过守恒检验的模型评估结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: A benchmark that asks one question of any AI hydrologic model: **does it
> L41:  Any AI hydrologic model enters through the /io contract, HydroTuring probes it against mass, energy and momentum, 
> L45: A benchmark that only checks closure is trivially gamed. A set of deliberately

## 星数曲线

```mermaid
xychart-beta
    title "Flood-Lab/HydroTuring 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-02 41 → 2027-01-01 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `77a75b8d3223` · [字段定义](../../DATASET.md)*
