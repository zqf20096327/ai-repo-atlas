# alan-turing-institute/CleverCSV

⭐ 1,346 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alan-turing-institute/CleverCSV) · [官网](https://clevercsv.readthedocs.io) · 组织维护

**为处理混乱 CSV 文件的 Python 开发者提供方言检测与标准库替代**

CleverCSV 是 Python csv 模块的 drop-in 替代库，核心机制是基于行长度模式与单元格数据类型模式的 CSV 方言（分隔符、引号、转义符）自动检测，作者称对非标准 CSV 检测准确率达 97%。同时提供 detect/standardize/view/explore/code 等 CLI 命令，可生成导入代码、输出 RFC-4180 标准化文件、启动已加载文件的交互式 Python shell，并支持 pre-commit 钩子在提交前标准化 CSV。核心版仅含库，CLI 需安装 full 版本。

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

- csv 模块的 drop-in 替代，改进方言检测
- 基于行长度与单元格类型模式的检测方法，论文可引用
- CLI 提供 detect/standardize/view/explore/code 命令
- pre-commit 钩子阻止提交非标准 CSV

## 适用场景

- 加载分隔符或编码不明的 CSV 文件时自动检测方言
- 将混乱 CSV 批量标准化为 RFC-4180 格式
- 生成读取指定 CSV 的 Python 代码片段
- 团队仓库中用 pre-commit 保证 CSV 格式规范

## 场景标签

 · 领域:数据处理/数据清洗

## 证据(README 行号)

> L85: dialect will give you *some* table. In CleverCSV we use a technique based on
> L87: resulting cells. With our method we achieve 97% accuracy for dialect

## 星数曲线

```mermaid
xychart-beta
    title "alan-turing-institute/CleverCSV 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 1342 --> 1347
    line [1343, 1344, 1345, 1344, 1346, 1346]
```

2026-11-23 1,343 → 2026-12-22 1,346（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b3b97ad092d1` · [字段定义](../../DATASET.md)*
