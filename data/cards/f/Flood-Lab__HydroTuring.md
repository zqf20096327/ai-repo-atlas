# Flood-Lab/HydroTuring

⭐ 42 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Flood-Lab/HydroTuring) · [官网](https://flood-lab.github.io/HydroTuring/) · 组织维护 · 中文 README

**面向水文 AI 模型的质量/能量/动量守恒基准测试套件**

HydroTuring 是一个水文模型基准：任何 AI 水文模型通过 /io 契约接入后，运行 49 个探针（质量 33、能量 7、动量 9）检验水量平衡、能量平衡与汇流守恒，输出逐项通过/失败的判定及理由。仓库内置多个故意违反守恒的参考模型用于验证探针有效性，探针须先通过完全守恒模型并捕获对应破损模型方可合入。社区可提交探针或模型提案，合入一个探针或五个被接受的模型提案可获论文共同署名。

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

- 49 个守恒探针：质量 33、能量 7、动量 9
- 通过 /io 契约接入任意 AI 水文模型并输出带理由的判定
- 内置故意破损的参考模型（如 reference_cheater）验证探针效力
- 探针合入门槛：须通过精确守恒模型并捕获目标破损模型

## 适用场景

- 检验我的水文模型水量/能量收支是否闭合
- 以社区名义提交守恒探针并参与论文署名
- 用输出契约把自有模型接入基准并获取逐项判定

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: A benchmark that asks one question of any AI hydrologic model: **does it
> L41:  Any AI hydrologic model enters through the /io contract, HydroTuring probes it against mass, energy and momentum, 
> L59: Forty-nine: thirty-three under mass, seven under energy and nine under momentum.

## 星数曲线

```mermaid
xychart-beta
    title "Flood-Lab/HydroTuring 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-03 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fa4ae7915c7b` · [字段定义](../../DATASET.md)*
