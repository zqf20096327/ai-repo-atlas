# a-r-j/CPDB

⭐ 36 · Jupyter Notebook · MIT · 推送 2026-12-05 · [GitHub](https://github.com/a-r-j/CPDB) · 个人维护

**供科研开发者把 PDB 蛋白结构文件解析为 DataFrame 的 Cython 库**

用 Cython 实现的 PDB 文件解析库：将 PDB 结构文件读取并转换为 pandas DataFrame 或 dict[str, numpy.ndarray]，支持本地文件、.pdb.gz/.ent.gz 压缩文件、PDB 字符串、四字符 PDB 编号（自动从 RCSB 下载）以及 UniProt ID（自动从 AlphaFold DB 下载 AF2 模型）。README 给出与 ProDy、RDKit、Biotite、BioPandas、Biopython 的解析耗时基准并附可复现的 benchmark notebook。Python 3.11–3.13 支持，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cython 实现，支持 PDB 文件→pandas.DataFrame / numpy dict 转换
- 支持 gzip 压缩文件、RCSB 在线下载、AlphaFold DB (AF2) 模型获取
- 提供基准对比（ProDy/RDKit/Biotite/BioPandas/Biopython）及可复现 notebook
- PyPI 发布（cpdb-protein），uv 开发工作流，CI 覆盖 Python 3.11–3.13

## 适用场景

- 把本地或 RCSB 上的蛋白结构文件读成 DataFrame 做结构分析
- 下载 UniProt 对应的 AlphaFold 预测结构并解析
- 为结构生物学/机器学习流程准备结构化蛋白坐标数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: Cython implementation of PDB -> DataFrame parsing
> L71: |`uniprot_id`|`str`|`None`|UniProt accession (e.g. `"Q8W3K0"`). The AlphaFold prediction is downloaded from AlphaFo
> L19:  Bar chart of time to parse 15 PDB files (4.9M atoms): CPDB 1.04 s (0.74 s returning a dict), ProDy 3.44 s, RDKit 4

## 星数曲线

```mermaid
xychart-beta
    title "a-r-j/CPDB 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-10 36 → 2026-12-09 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `a95e7d4894cf` · [字段定义](../../DATASET.md)*
