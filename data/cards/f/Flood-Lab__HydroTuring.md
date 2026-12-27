# Flood-Lab/HydroTuring

⭐ 41 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Flood-Lab/HydroTuring) · [官网](https://flood-lab.github.io/HydroTuring/) · 组织维护 · 中文 README

**面向水文 AI 模型的物理守恒基准测试套件**

HydroTuring 是一个对 AI 水文模型进行物理一致性评测的基准：通过 /io 契约接入任意模型，用 42 个探针（29 个质量、7 个能量、6 个动量）检验水量平衡闭合、能量平衡与汇流守恒，全部探针通过才判定 PASS。仓库内置一组刻意违反守恒的参考模型用于验证探针的区分能力，探针合并需通过接受门槛。社区可提交探针或模型提案，合并的探针与被接受的模型提案可获得论文署名。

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

- 42 个探针覆盖质量、能量、动量三类守恒检验
- 通过 /io 契约接入任意 AI 水文模型并输出带理由的判定
- 内置刻意破坏守恒的参考模型（如 reference_cheater）用于探针校验
- 社区提案探针/模型可获论文共同署名

## 适用场景

- 检验我的水文模型的水量与能量收支是否闭合
- 为基准贡献新的物理守恒探针
- 评估模型在极端降雨、干旱等反事实场景下的响应是否符合物理约束

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L12: A benchmark that asks one question of any AI hydrologic model: **does it
> L59: Forty-two: twenty-nine under mass, seven under energy and six under momentum.

## 星数曲线

```mermaid
xychart-beta
    title "Flood-Lab/HydroTuring 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-28 41 → 2026-12-27 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e22fc7e6a2f` · [字段定义](../../DATASET.md)*
