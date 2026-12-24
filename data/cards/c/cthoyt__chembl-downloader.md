# cthoyt/chembl-downloader

⭐ 95 · Jupyter Notebook · MIT · 推送 2026-12-11 · [GitHub](https://github.com/cthoyt/chembl-downloader) · [官网](https://chembl-downloader.readthedocs.io) · 个人维护

**给计算化学研究者的 ChEMBL 数据可复现下载查询工具**

一个 Python 库与 CLI，用于以可复现方式下载、解压、连接和查询 ChEMBL 数据库：支持 SQLite dump 的自动下载与缓存（经 pystow 存放）、SDF 分子文件读取、SMILES 迭代、Morgan 指纹文件下载与 chemfp 加载，以及直接执行 SQL 返回 pandas DataFrame。可指定或自动发现版本，提供命令行接口，兼容 ChEMBL 历代版本。面向化学信息学、药物学与机器学习领域的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动下载并缓存 ChEMBL SQLite dump，支持 connect/cursor/query 接口
- supplier() 直接产出 RDKit 分子对象，get_substructure_library() 可复现构建子结构库
- 支持 Morgan 指纹文件下载与 chemfp 加载
- 提供 CLI（download/test/history 等子命令）

## 适用场景

- 在论文工作流中以固定版本号可复现地获取 ChEMBL 数据
- 用 SQL 查询 ChEMBL 并加载到 pandas 做下游分析
- 批量读取 SDF 分子并迭代 SMILES
- 下载预计算的 Morgan 指纹用于分子机器学习

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L26: Reproducibly download, open, parse, and query ChEMBL.
> L175: ChEMBL makes a file containing pre-computed 2048 bit radius 2 morgan
> L271: `chembl-downloader` is compatible with all versions of ChEMBL (with a few

## 星数曲线

```mermaid
xychart-beta
    title "cthoyt/chembl-downloader 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-12-13 95 → 2026-12-24 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e0dfc85ecc7e` · [字段定义](../../DATASET.md)*
