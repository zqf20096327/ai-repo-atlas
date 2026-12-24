# PHANI465/agentforge-sentinel

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PHANI465/agentforge-sentinel) · [官网](https://agentforge-sentinel.vercel.app) · 个人维护

**给反欺诈调查员的工作台：核对单据差异、ML 排序风险支付**

基于 FastAPI、PostgreSQL 与 React/TypeScript 的欺诈调查工作台，数据均为合成数据、所有操作为模拟执行。核心机制：浏览器端解析 PDF/XLSX/DOCX 并比对发票、订单、交付记录间的金额与数量差异；用直方图梯度提升模型对合成交易做欺诈评分排序（平均精度 0.817），每次调查记录在案并要求人工批准后才执行动作。限制：不接受银行连接、不执行真实支付、浏览器模式无文档 AI 调用、扫描 PDF 需 OCR 而本版本不提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发票/订单/交付记录间的金额与数量差异检测，附来源摘录
- scikit-learn 直方图梯度提升模型的欺诈交易评分与排序
- 每次操作需人工明确批准，调查过程记录在案
- 浏览器端文档解析：文件保留在标签页内存，不调用文档 AI

## 适用场景

- 核对发票与采购订单、交付记录之间的价格和数量差异
- 按风险分数排序待调查的合成支付交易并记录调查过程
- 本地浏览样例发票并自行核验数字

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **A fraud investigation workbench that finds suspicious payments, shows the evidence, and leaves the decision to a p
> L66: |**Case workbench**|Scores synthetic transactions, records investigations, displays evidence and requires explicit 
> L100: |ML|Frozen synthetic p1 protocol, chronological evaluation and registered histogram gradient boosting model|

## 星数曲线

```mermaid
xychart-beta
    title "PHANI465/agentforge-sentinel 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `867b6875c893` · [字段定义](../../DATASET.md)*
