# mercator-ocean/oceanbench

⭐ 59 · Python · 推送 2026-12-17 · [GitHub](https://github.com/mercator-ocean/oceanbench) · 组织维护

**面向海洋预报系统的基准评测工具，对比参考数据与观测**

OceanBench 是 Mercator Ocean International 开发的基准评测库：将海洋预报系统（challenger）的预报结果与参考数据集（如 GLORYS 再分析、GLO12 分析）及观测对比，输出分数表并写入 scores JSON 文件。提供 CLI 与 Python API，支持官方区域或自定义区域评测、并行评测多个系统、结果上传 S3，官方分数表在网站上发布并可导出 CSV/Parquet/Zarr。还开放 1993–2019 年 GLORYS 训练数据集供训练模型。1/12° 分辨率评测依赖 Copernicus Marine Toolbox 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI（oceanbench evaluate）与 Python API 两种评测方式
- 官方分数表支持 CSV/Parquet/Zarr 导出及 Scores API 获取
- 开放 1/12° 与 1° GLORYS 再分析训练数据集（xarray 惰性加载）
- 支持自定义区域（bounding box JSON）与多系统并行评测

## 适用场景

- 为我的海洋预报系统计算官方基准分数并提交
- 下载 GLORYS 数据训练数据驱动的海洋预报模型
- 在 HPC 离线节点上运行海洋基准评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: OceanBench is a benchmarking tool to evaluate ocean forecasting systems against reference ocean analysis datasets (
> L69: The evaluation of a system runs several evaluation methods against a set of forecasts (produced by the system), nam
> L15: OceanBench's scientific paper is published in NeurIPS 2025 and is accessible at https://openreview.net/forum?id=wZG

## 星数曲线

```mermaid
xychart-beta
    title "mercator-ocean/oceanbench 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 52 --> 60
    line [53, 54, 55, 57, 58, 59, 59]
```

2026-11-19 53 → 2026-12-18 59（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3c8a1044da28` · [字段定义](../../DATASET.md)*
