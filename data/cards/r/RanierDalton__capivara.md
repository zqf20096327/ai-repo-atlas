# RanierDalton/capivara

⭐ 3 · Python · 推送 2026-12-24 · [GitHub](https://github.com/RanierDalton/capivara) · 个人维护

**巴西 NDA 合同可审计分析：LLM 提取附引文核验**

面向巴西保密协议（NDA）的可审计分析工具：上传 PDF 后由 LLM 提取当事方、期限、罚金、条款与 CNPJ 登记状态，每条提取结果需在 PDF 中定位到引文，数值不一致标记为 diverge，未定位到标记为 nao_ancorado。风险评分由固定 YAML 规则决定而非 LLM 打分，关键项需人工复核并保留新旧两个评分。合同内容按合同级密钥加密，删除合同时销毁密钥。基于 FastAPI 与 Postgres，作者声明为学习/作品集项目的第 0 阶段，无登录功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条提取数据强制引用 PDF 原文并代码核验，未命中即标记 nao_ancorado
- 风险评分由 config/score_nda.yaml 固定规则计算，LLM 不打分
- 合同内容按合同级密钥加密，删除合同即销毁密钥
- 可选接入 BrasilAPI 与 CEIS/CNEP 查询 CNPJ 状态与制裁记录

## 适用场景

- 对巴西 NDA 做初筛并逐点核验提取结果
- 需要每条结论可溯源到合同原文的合同审阅流程
- 在人工复核前生成带解释的风险评分

## 场景标签

`文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Análise auditável de acordos de confidencialidade (NDA) brasileiros. Você envia um PDF e recebe as partes, os prazos
> L13: Um LLM lê contratos bem, mas pode inventar. Aqui, nada do que ele diz é aceito sem verificação:
> L17: 3. **O score segue regras fixas**, em config/score_nda.yaml. O LLM não dá nota.

## 星数曲线

```mermaid
xychart-beta
    title "RanierDalton/capivara 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `85951a4420ab` · [字段定义](../../DATASET.md)*
