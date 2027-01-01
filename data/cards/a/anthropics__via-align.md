# anthropics/via-align

⭐ 79 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/anthropics/via-align) · 组织维护

**给结构生物学研究者：蛋白质结构快速搜索与比对工具**

命令行蛋白质结构比对与搜索工具：支持两两比对、文件夹/数据库搜索和全对全比较，输入 PDB 或 mmCIF（可 gzip 压缩），输出含 score、Z-score、RMSD、覆盖率、恒等度等列的表格。搜索之外引入第三链投票机制调整远缘同源物的比对，结果可随运行中的其他链而变化。以 C++ 源码构建，运行依赖 mkdssp 4.3+；作者声明为研究产物，不再维护且不接受贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持搜索、比对、全对全与成对比对四种模式
- 读取 PDB/mmCIF 文件（含 .gz），递归读子文件夹
- 输出 TSV 表格含 score、Z、RMSD、cover 等列
- 第三链投票调整机制（--adjust off 可关闭）

## 适用场景

- 在 PDB/mmCIF 结构库中查找与查询蛋白相似的链
- 比较两个蛋白结构的折叠相似程度
- 对大型结构数据库建立索引加速少量查询的搜索

## 场景标签

 · 领域:生命科学/结构生物学

## 证据(README 行号)

> L5: via-align finds and aligns similar protein structures. A **search** finds and ranks the hits of each query; an **ali
> L18: - **To build:** Linux with glibc on x86-64 or ARM64, with g++ 11 or later (not clang), make and zlib's headers. Deb

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/via-align 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 50 --> 81
    line [52, 63, 67, 70, 72, 73, 76, 77, 79, 79]
```

2026-12-19 52 → 2027-01-01 79（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `9eec5230d0c0` · [字段定义](../../DATASET.md)*
