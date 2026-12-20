# MIT-LCP/croissant-baker

⭐ 25 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/MIT-LCP/croissant-baker) · [官网](https://lcp.mit.edu/croissant-baker/) · 组织维护

**为 ML 数据集目录生成 Croissant 标准元数据的 CLI 工具**

从本地文件目录读取 CSV、Parquet、DICOM、VCF、HDF5、图像等 20 余种格式，自动推断类型并生成 Croissant JSON-LD 数据集元数据，面向向 PhysioNet 或 NeurIPS Datasets & Benchmarks 提交数据集的用户。内置 MCP 服务器（dry_run/bake/validate 三个工具）与 Agent Skill，供 MCP 客户端调用；仅读本地文件、不发网络请求。提供 RAI 元数据配置、基因组样本标识符默认隐藏、经 mlcroissant 的规范校验与 dry-run 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 CSV/Parquet/医学影像/基因组/结构生物学等 20 余种格式的类型推断
- 内置本地 MCP 服务器（stdio）与 Agent Skill，支持 dry_run、bake、validate 三个工具
- 基因组样本标识符默认隐藏，RAI 元数据经 CLI 标志或 rai.yaml 配置
- 生成结果经 mlcroissant 按 Croissant 规范校验

## 适用场景

- 为提交 NeurIPS Datasets & Benchmarks 的数据集生成元数据
- 为 PhysioNet 数据准备标准化 Croissant 描述文件
- 通过 MCP 客户端让 agent 代为生成与校验数据集元数据

## 场景标签

 · 领域:科研数据管理/数据集元数据

## 证据(README 行号)

> L15:  Automatically generate Croissant JSON-LD metadata for ML datasets — e.g. for PhysioNet, NeurIPS Datasets &amp; Ben
> L62: croissant-baker ships a local MCP server and
> L126: - **Automatic type inference** for all supported formats

## 星数曲线

```mermaid
xychart-beta
    title "MIT-LCP/croissant-baker 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `76d769cf4ef7` · [字段定义](../../DATASET.md)*
