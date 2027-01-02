# King-of-Jimoto/Human-Slop-Papers

⭐ 7 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/King-of-Jimoto/Human-Slop-Papers) · 个人维护

**AI 生成论文/实现/基准验证线索与最小复现脚本集（未经人工复核）**

以验证笔记形式收录 AI 抽取的确认候补（verification leads）与最小复现脚本，覆盖 AI 论文的数式与表格、公开实现与评测基准：共 125 条记录，按实现/基准表/数式证明/数值计算分类，附 AI 伪影响度分级（Critical/High/Medium/Low），并区分未确认候补与已知/已报告/已修复项。部分条目通过 Lean 4、Rocq、Z3 做机器检查，另含独立复现日志。提供 catalog.json、llms.txt 与 PaperCVE Skill 等机器可读索引。README 明确声明全部内容由 AI 生成、未经人工审核、非确定性结论，使用前需运行复现代码并核对原论文与官方代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 125 条记录：未确认/数理性质 81 条，已知/已报告/已修复 44 条
- 机器检查：Lean 4 联动 75 条，另有 Rocq 12、Z3 13 条目检查
- 复现环境分布：Python 标准库 66 / PyTorch CPU 19 / 需外部包或数据 40
- 机器可读索引 catalog.json · llms.txt · PaperCVE Skill

## 适用场景

- 在复现或引用某篇 AI 论文前查找是否有已记录的实现/数式疑点
- 为论文实现与评测基准的数值稳定性问题寻找最小复现脚本
- 以机器可读索引（catalog.json/llms.txt）接入自动化工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: AI 論文の数式・掲載表や公開実装・評価ハーネスについて、AI が抽出した**確認候補と再現スクリプト**をまとめた検証ノートです。
> L16: > Exploratory AI-generated leads and minimal reproducers for AI papers, reference implementations, numerical kernel
> L29: |収録件数（優先／既知の区分）|全 **125 件** — 未確認・数理的性質 **81 件**（本文表示） / 既知・既報・修正済 **44 件**（ドロップダウン格納）|

## 星数曲线

```mermaid
xychart-beta
    title "King-of-Jimoto/Human-Slop-Papers 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-31 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2af8cfee2319` · [字段定义](../../DATASET.md)*
