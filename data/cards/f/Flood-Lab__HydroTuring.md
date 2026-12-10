# Flood-Lab/HydroTuring

⭐ 41 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/Flood-Lab/HydroTuring) · [官网](https://flood-lab.github.io/HydroTuring/) · 组织维护

**检验 AI 水文模型是否守恒质量/能量/动量的基准**

HydroTuring 是一个面向 AI 水文模型的物理守恒基准：任何模型经 /io 契约接入后，接受 40 个探针（质量 27、能量 7、动量 6）的检验，全部通过才判定 PASS。仓库内置多个故意违反守恒的模型用于验证探针的捕获能力，每个探针需通过精确守恒参考模型并捕获对应坏模型后才能合并。贡献者合并一个探针或提交五个被接受的模型提案可获论文共同署名，通过 CLI（ht 命令）运行评测。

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

- 40 个守恒探针：质量 27、能量 7、动量 6
- 通过 /io 契约接入任意 AI 水文模型并输出判定与理由
- 内置 reference_cheater 等故意违约模型验证探针有效性
- 合并探针或五个被接受模型提案可获论文署名

## 适用场景

- 评测我的 AI 水文模型是否满足水量/能量/动量守恒
- 为基准提交新的守恒检验探针
- 提交待评测的水文模型加入论文

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: A benchmark that asks one question of any AI hydrologic model: **does it
> L41:  Any AI hydrologic model enters through the /io contract, HydroTuring probes it against mass, energy and momentum, 
> L35: $ ht run --model reference_bucket --probe mass/catchment-closure

## 星数曲线

```mermaid
xychart-beta
    title "Flood-Lab/HydroTuring 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-15", "2026-12-10"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-11 39 → 2026-12-10 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eb2484f08113` · [字段定义](../../DATASET.md)*
