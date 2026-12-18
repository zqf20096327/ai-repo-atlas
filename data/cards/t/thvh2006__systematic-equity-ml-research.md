# thvh2006/systematic-equity-ml-research

⭐ 3 · Jupyter Notebook · 推送 2026-12-15 · [GitHub](https://github.com/thvh2006/systematic-equity-ml-research) · [官网](https://thvh2006.github.io/systematic-equity-ml-research/) · 个人维护

** bounded ML 行业 ETF 配置研究案例：负结果与可复现审计材料**

一个已完成、结果为负的量化研究案例：检验带约束的机器学习模型在扣费后能否跑赢动量与等权配置的行业 ETF 月度策略，主测试区间 2023–2025 中未确立优势。仓库提供 12 页论文、决策备忘、19 表格 Excel 复核、交互式仪表盘、八个 notebook、试炼登记与模型卡等审计工件，并附公开校验脚本可重算指标与哈希；不含实时行情与预测信号，数据源不含私有输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 负对比结果：ML 模型未跑赢动量与等权，结论可审计
- 8 个研究 notebook 与试炼登记覆盖全部六个候选模型
- 公开校验脚本重算指标、收益与发布文件哈希
- 成本/滑点敏感性拆解 ML 落后原因

## 适用场景

- 查看一个完整的 ML 量化研究负结果及其证据链
- 复算与核验已保存的回测指标与账户恒等式
- 研究公司行动（拆分/分红/停牌）会计处理对回测的影响

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: A completed retrospective research case with a negative comparative result: the development-selected ML model does n
> L32: |Research paper: PDF · DOCX · Markdown|12-page academic paper, method, test results, diagnostics and limitations|
> L36: |Eight research notebooks|Executed questions, HTML tables, rendered figures and interpretations from source audit t

## 星数曲线

```mermaid
xychart-beta
    title "thvh2006/systematic-equity-ml-research 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2400dabec02b` · [字段定义](../../DATASET.md)*
