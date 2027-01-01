# alan-turing-institute/CleverCSV

⭐ 1,351 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alan-turing-institute/CleverCSV) · [官网](https://clevercsv.readthedocs.io) · 组织维护

**为开发者处理混乱 CSV 文件的 Python 库：自动检测文件方言**

Python 包，提供内置 csv 模块的直接替换品，核心是基于行模式与单元格类型模式的方言检测方法，作者报告在混乱 CSV 文件上较标准库有 21% 的提升。附带的命令行工具支持检测方言、标准化为 RFC-4180 格式、生成导入代码、终端查看与交互式探索。提供 Python 库与 CLI 两种形态，可通过 pre-commit 钩子集成到版本控制流程；方言检测方法源自一篇学术论文。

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

- 基于行长度与单元格类型模式的 CSV 方言自动检测
- 内置 csv 模块的 drop-in 替换及 detect_dialect/read_table 等辅助函数
- CLI 支持 detect/standardize/code/explore/view 命令
- 提供 pre-commit 钩子防止提交非标准 CSV 文件

## 适用场景

- 读取格式不明的混乱 CSV 文件时自动确定分隔符等方言
- 将 CSV 文件批量标准化为 RFC-4180 格式
- 生成正确的 CSV 导入代码或直接进入交互式探索
- 通过 pre-commit 保持仓库中 CSV 文件格式统一

## 场景标签

 · 领域:数据处理/数据清洗

## 证据(README 行号)

> L75: automatically detects (with high accuracy) the format (*dialect*) of CSV
> L85: dialect will give you *some* table. In CleverCSV we use a technique based on
> L87: resulting cells. With our method we achieve 97% accuracy for dialect

## 星数曲线

```mermaid
xychart-beta
    title "alan-turing-institute/CleverCSV 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1342 --> 1352
    line [1343, 1344, 1345, 1344, 1346, 1347, 1348, 1350, 1351, 1351]
```

2026-12-02 1,343 → 2027-01-01 1,351（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `87433fa639ce` · [字段定义](../../DATASET.md)*
