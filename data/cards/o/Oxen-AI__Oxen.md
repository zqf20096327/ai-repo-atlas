# Oxen-AI/Oxen

⭐ 1,214 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Oxen-AI/Oxen) · [官网](https://oxen.ai) · 组织维护

**面向大数据集的版本控制系统，类 git 管理百万级文件**

由 Rust 编写、Python 封装的数据版本控制系统，接口沿用 git 命令（init/add/commit/push/pull），面向机器学习训练数据、模型权重、游戏素材等大型数据仓库的版本管理。支持图像、音频、视频、文本及 parquet/csv/jsonl 等表格数据，官方称可索引百万级文件与 TB 级数据。提供 CLI、oxenai Python 包与 HTTP API 三种使用方式，数据可托管在 OxenHub 或自托管 oxen-server（不支持 Windows）。构建时可选 FFmpeg 缩略图、OpenTelemetry 追踪与 Prometheus 指标等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类 git 命令行工作流（init/add/commit/push/clone）
- CLI、Python 包（oxenai）、HTTP API 三种访问方式，支持自托管 oxen-server
- 表格数据原生处理：可索引与查询 csv/parquet/jsonl
- Merkle 树缓存文件元数据；构建支持 FFmpeg 缩略图与 OpenTelemetry 追踪

## 适用场景

- 为机器学习训练数据与模型权重做版本管理
- 团队协作维护百万级图像/音视频数据集
- 用 parquet/csv 标注文件的版本化与查询
- 自托管服务器管理大规模数据仓库

## 场景标签

 · 领域:数据基础设施/版本控制

## 证据(README 行号)

> L27: Oxen is a lightning fast data version control system for large datasets. We aim to make versioning data as easy as 
> L39: Use Oxen through the oxen CLI, the oxenai Python package 🐍, or the HTTP API, and host your repositories on Oxen.ai 
> L83: |`oxen-server`|✅|✅|❌|

## 星数曲线

```mermaid
xychart-beta
    title "Oxen-AI/Oxen 星数(近 13 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02"]
    y-axis "stars" 1199 --> 1215
    line [1203, 1205, 1204, 1200, 1208, 1209, 1210, 1211, 1210, 1211, 1213, 1214, 1214]
```

2026-10-30 1,203 → 2026-12-02 1,214（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `354cdc661eaa` · [字段定义](../../DATASET.md)*
