# mercator-ocean/oceanbench

⭐ 57 · Python · 推送 2026-11-28 · [GitHub](https://github.com/mercator-ocean/oceanbench) · 组织维护

**为海洋预报系统提供统一基准评测与训练数据访问的工具**

OceanBench 是 Mercator Ocean International 开发的基准评测工具：将海洋预报系统的输出（challenger 数据集）与 GLORYS 再分析等参考数据集及观测对比，输出分数表与 scores.json 文件。提供 pip 安装的 Python 库、CLI（oceanbench evaluate）、可配置官方/自定义区域评测，并开放 1993–2019 GLORYS 训练数据访问与 EDITO 数据目录。1/12° 分辨率评测依赖 Copernicus Marine Service 认证，官方提交需通过 issue 附加数据或可复现代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 CLI 与 Python API 对预报系统输出与参考数据/观测计算分数表
- 开放 1993–2019 GLORYS 再分析训练数据（1/12° 与 1° 两种轨道）
- 官方排行榜可导出 CSV/Parquet/Zarr 或经 Scores API 获取
- 支持自定义区域 JSON 与 S3 分数上传，可离线运行于 HPC

## 适用场景

- 提交海洋预报系统参与官方基准评测并更新分数
- 训练数据驱动的海洋预报模型
- 按自定义海区评估预报系统表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: OceanBench is a benchmarking tool to evaluate ocean forecasting systems against reference ocean analysis datasets (
> L19:   title={OceanBench: A Benchmark for Data-Driven Global Ocean Forecasting systems},

## 星数曲线

```mermaid
xychart-beta
    title "mercator-ocean/oceanbench 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 48 --> 58
    line [49, 50, 49, 52, 53, 54, 55, 57, 57]
```

2026-10-27 49 → 2026-11-29 57（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef6a0e92dbf4` · [字段定义](../../DATASET.md)*
