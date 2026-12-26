# Flood-Lab/HydroTuring

⭐ 41 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Flood-Lab/HydroTuring) · [官网](https://flood-lab.github.io/HydroTuring/) · 组织维护 · 中文 README

**检验 AI 水文模型是否守恒质量、能量与动量的基准**

面向 AI 水文模型的物理守恒基准套件：模型经由 /io 契约接入，被 41 个探针（28 个质量、7 个能量、6 个动量）检验水量、能量收支是否闭合、汇流是否守恒动量，全部探针通过才判定 PASS。仓库内置多个故意不守恒的 broken 模型，探针须通过精确守恒参考模型并捕获对应的 broken 模型才能合并。社区可通过 Discord 提交探针或模型，合并的探针与获采纳的模型提案可获得论文署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个探针覆盖质量、能量、动量三类守恒检验
- 内置 reference_cheater 等故意破缺模型用于反作弊验证
- 模型经由 /io 契约接入，要求报告绝对存储状态而非趋势
- 提供 ht run / ht list 命令行工具

## 适用场景

- 评估我的水文 AI 模型水量与能量收支是否闭合
- 为新提出的物理守恒探针贡献并署名论文
- 检验模型在极端降雨、干旱等反事实情景下的物理一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: A benchmark that asks one question of any AI hydrologic model: **does it
> L41:  Any AI hydrologic model enters through the /io contract, HydroTuring probes it against mass, energy and momentum, 
> L59: Forty-one: twenty-eight under mass, seven under energy and six under momentum.

## 星数曲线

```mermaid
xychart-beta
    title "Flood-Lab/HydroTuring 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-27 41 → 2026-12-26 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e533de88dbda` · [字段定义](../../DATASET.md)*
