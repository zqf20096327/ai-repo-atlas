# a-r-j/CPDB

⭐ 36 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/a-r-j/CPDB) · 个人维护

**为 Python 用户提供 PDB 蛋白质结构文件的快速解析库**

用 Cython 实现的 PDB 文件解析库，将蛋白质结构文件转换为 pandas DataFrame 或 numpy 字典。支持四种输入源：本地 .pdb/.pdb.gz 文件、PDB 字符串、RCSB 四字符 PDB 编号（自动下载）、UniProt 登录号（自动下载 AlphaFold DB 预测结构，可选模型版本）。输出包含原子坐标、占据率、B 因子、元素符号等字段。以 PyPI 包发布，支持 Python 3.11–3.13，附 benchmark.ipynb 复现基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cython 实现的 PDB → DataFrame 解析
- 四种输入源：文件/.gz、字符串、PDB 编号、UniProt ID（含 AlphaFold DB 下载）
- 输出 pandas DataFrame 或 numpy 字典两种格式
- 提供 benchmark.ipynb 基准复现

## 适用场景

- 把蛋白质结构文件解析成表格数据供下游处理
- 通过 PDB 编号或 UniProt ID 直接拉取并解析结构
- 批量解析 PDB 文件为 DataFrame 做结构数据分析

## 场景标签

 · 领域:生命科学/结构生物信息

## 证据(README 行号)

> L13: Cython implementation of PDB -> DataFrame parsing
> L71: |`pdb_code`|`str`|`None`|Four-character PDB identifier (e.g. `"3eiy"`). The structure is downloaded from RCSB (`fil
> L72: |`uniprot_id`|`str`|`None`|UniProt accession (e.g. `"Q8W3K0"`). The AlphaFold prediction is downloaded from AlphaFo

## 星数曲线

```mermaid
xychart-beta
    title "a-r-j/CPDB 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-27 36 → 2026-12-26 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ef10da2b8ae7` · [字段定义](../../DATASET.md)*
