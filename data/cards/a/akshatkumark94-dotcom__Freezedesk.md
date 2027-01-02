# akshatkumark94-dotcom/Freezedesk

⭐ 6 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/akshatkumark94-dotcom/Freezedesk) · [官网](https://freezedesk.streamlit.app) · 个人维护

**面向印度银行的钱骡账户检测与冻结响应工作台**

端到端的钱骡账户检测与响应系统：对每个账户打分（XGBoost/LightGBM 集成，125 个信号），用 SHAP 生成英文解释，按四种追踪规则计算应冻结金额、只冻结涉案资金，跟踪每条冻结的法律期限（MHA SOP/银行政策），并以 SHA-256 哈希链记录每步操作。在 RBIH NFPC 数据集（16 万账户、约 4 亿笔交易）上构建和测试，模型只做建议、由人工官员决定每次冻结。可在 8 GB 内存笔记本上运行，提供 FastAPI 评分服务、Streamlit 官员控制台与一键演示。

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

- 账户风险评分 + SHAP 三条英文理由解释
- 四种资金追踪规则的 Hold Calculator，只冻结涉案金额而非整账户
- SHA-256 哈希链审计日志，篡改可检测
- FastAPI 评分 API 与法律期限时钟引擎

## 适用场景

- 银行反欺诈团队筛查钱骡账户并决定冻结范围
- 按 MHA SOP 跟踪冻结案件的解冻与申诉期限
- 对接核心银行系统的实时账户评分
- 反洗钱教学与研究中的可复现演示

## 场景标签

 · 领域:金融/反洗钱

## 证据(README 行号)

> L10: **FreezeDesk** is an end-to-end workbench for catching money-mule accounts in Indian banks and responding fairly. I
> L32: **FreezeDesk sits in the middle.** It finds likely mules early, explains *why*, holds only the money traced to the 
> L86: |**Explanations**|SHAP values turn every score into three plain-English reasons, such as *"Share of round amounts i

## 星数曲线

```mermaid
xychart-beta
    title "akshatkumark94-dotcom/Freezedesk 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-24 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `554c8e4e4db6` · [字段定义](../../DATASET.md)*
