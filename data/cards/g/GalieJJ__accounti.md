# GalieJJ/accounti

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/GalieJJ/accounti) · 个人维护

**德国中小企业自托管 AI 记账自动化工具**

面向德国中小企业财务记账（Buchhaltung）的开源自托管工具：从邮件、文件夹、电子发票与银行接口（FinTS）收取凭证与流水，按 SKR03/SKR04 科目分类生成记账分录，支持增值税预申报、BWA 报表、固定资产与年度结算，并以 DATEV EXTF 格式导出。机制上以规则优先、LLM 辅助分类（带置信度与理由）、人工监督复核；包含不可篡改的哈希链日志与多角色权限。当前处于活跃开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SKR03/SKR04 科目分类：规则引擎 + LLM 辅助，输出置信度与理由
- 电子发票（XRechnung/ZUGFeRD）接收与开具，DATEV EXTF 导出
- FinTS 银行直连、SEPA 批量付款与哈希链不可篡改日志
- 自托管运行：docker compose + PostgreSQL，界面支持德/英双语

## 适用场景

- 把每周手工凭证归类工作交给规则与 AI 预分类后人工复核
- 在本地自己掌控财务数据并直接生成 DATEV 导出文件给税务顾问
- 自动化银行流水与凭证的对账及开放项目管理
- 按月生成增值税预申报数据与 BWA 经营分析

## 场景标签

`工作流自动化` `文档解析` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: **accounti** macht die laufende Buchhaltung kleiner und mittlerer Unternehmen in Deutschland im eigenen Haus möglic
> L60: |✅|**KI-Kontierung**|SKR03/SKR04-Zuordnung per Regelwerk + LLM, mit Confidence und Begründung|
> L121: - Ein LLM-Zugang (Anthropic API, OpenAI, oder lokales Modell via Ollama)

## 星数曲线

```mermaid
xychart-beta
    title "GalieJJ/accounti 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6b769f1a527b` · [字段定义](../../DATASET.md)*
