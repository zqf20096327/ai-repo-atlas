# Davidkp8/ProveIt

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Davidkp8/ProveIt) · 个人维护

**检查 ML 评估与 README 图表的 Claude Code 技能集**

三个 Claude Code 技能的插件包：leakage-check 检查模型分数在新数据上是否成立（数据泄漏、划分错误、测试集调参、不公平基线）；readme-check 将 README 中每张图追溯到产生它的运行并尽可能复现；latex-docker 通过 Docker 中的 TeX Live 构建 .tex 的 PDF 并按日志修复。前两个默认只审查报告，latex-docker 会修改文件。依赖 Claude Code，附作者自评的小样本对比实验，声明非基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- leakage-check 用 split_overlap.py 只读比较训练/测试 CSV 的重复行、共享组与日期重叠
- readme-check 用 list_figures.py 定位 Markdown 中的图并追溯来源
- latex-docker 在无网络容器内以只读挂载运行 TeX Live 构建 PDF
- 作者提供了 6 个小项目的对照实验，并声明非基准

## 适用场景

- 提交或发布前检查模型评估是否存在数据泄漏或划分问题
- 发布仓库前核验 README 中图表与数字是否可复现
- 不安装 LaTeX 即构建 .tex 报告的 PDF

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Claude Code skills for checking your work before you hand it in or publish it.
> L16: In Claude Code, run these one at a time:

## 星数曲线

```mermaid
xychart-beta
    title "Davidkp8/ProveIt 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9275bb6a9bde` · [字段定义](../../DATASET.md)*
