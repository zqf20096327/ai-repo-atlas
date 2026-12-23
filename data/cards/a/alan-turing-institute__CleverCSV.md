# alan-turing-institute/CleverCSV

⭐ 1,346 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/alan-turing-institute/CleverCSV) · [官网](https://clevercsv.readthedocs.io) · 组织维护

**面向数据工作者的 CSV 方言自动检测与处理库**

Python 包，为标准库 csv 模块提供即插即用的替代实现，核心是基于行长度模式与单元格数据类型模式的 CSV 方言自动检测，论文报告在非标准 CSV 上相比标准库有 21% 提升。同时提供 detect/standardize/view/explore/code 等子命令的 CLI，可生成导入代码、规范化为 RFC-4180 格式、在终端查看文件并启动已加载数据的交互式 Python 会话；支持 pre-commit 钩子在提交时自动规范化。安装途径为 PyPI 与 conda-forge。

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

- 基于行长度与数据类型模式的方言检测（论文报告 97% 准确率）
- 提供内置 csv 模块的 drop-in 替代及 detect_dialect/read_table/read_dataframe 等辅助函数
- CLI 支持 detect/standardize/view/explore/code 子命令与 Pandas DataFrame 集成
- 提供 pre-commit 钩子实现提交时 CSV 规范化

## 适用场景

- 读取分隔符/引号不明确的脏 CSV 文件时自动检测方言
- 将 CSV 文件批量规范化为 RFC-4180 标准格式
- 为 CSV 文件自动生成含正确方言的 Python 导入代码
- 在 git 仓库中通过 pre-commit 防止提交非标准 CSV

## 场景标签

 · 领域:数据处理/数据清洗

## 证据(README 行号)

> L85: dialect will give you *some* table. In CleverCSV we use a technique based on
> L87: resulting cells. With our method we achieve 97% accuracy for dialect

## 星数曲线

```mermaid
xychart-beta
    title "alan-turing-institute/CleverCSV 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 1342 --> 1347
    line [1343, 1344, 1345, 1344, 1346, 1346]
```

2026-11-24 1,343 → 2026-12-23 1,346（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2e5443f0a171` · [字段定义](../../DATASET.md)*
