# gokhandogan180385/story-vs-numbers

⭐ 19 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/gokhandogan180385/story-vs-numbers) · 个人维护

**面向 SEC 上市公司的财报风险早期预警筛查工具**

基于 SEC EDGAR 公开数据的财报风险筛查系统：对任意美国上市公司输出 Low/Elevated/High 风险卡，每项标记附带日期化英文理由。采用三层独立信号——法证会计比率（Beneish M-score、Benford 定律等）、业绩新闻稿宣传语言与基本面比对（Loughran-McDonald 语气、10-K 文本相似度）、EDGAR 机读警告事件。回测覆盖 9 家重述公司与 9 家同业对照，样本与阈值调优为已声明的限制。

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

- 三层信号：数字比率、文本故事、EDGAR 警告事件
- 每项风险标记附日期化英文理由，规则可审计
- 点对时（no hindsight）回测设计，9/9 案例提前出现信号
- 结果表随仓库附带，仪表盘与报告可离线重建

## 适用场景

- 在买入股票或授信前筛查观察名单公司的财报风险
- 法证会计师排定待核查公司的优先级
- 监管或研究场景下对所有申报人做可复现筛查

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### An open-source early-warning system for financial reporting risk
> L12: The card gives a Low, Elevated or High rating and a dated, plain-English reason for every point, for example *"late

## 星数曲线

```mermaid
xychart-beta
    title "gokhandogan180385/story-vs-numbers 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 6 --> 20
    line [7, 19, 19]
```

2026-12-06 7 → 2026-12-11 19（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b729e8ea4b83` · [字段定义](../../DATASET.md)*
