# aarifnepz/turkpii

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aarifnepz/turkpii) · 个人维护

**在土耳其语文本中发现并掩码个人数据（姓名/TCKN/电话/邮箱/IBAN）**

零依赖的 Python 包与 CLI：对土耳其语文本执行 PII 检测与掩码，覆盖姓名、T.C. Kimlik 号、电话、邮箱、IBAN 五类实体，内置校验和（TCKN 校验位、IBAN mod-97、真实区号）降低误报。支持五种掩码风格（tag/pseudonym/hash/redact/partial）、一致假名映射可在 LLM 回答后还原原值。默认无任何依赖；姓名检测可选安装土耳其语 BERT NER 模型（约 400 MB）或使用 1700 词 gazetteer 规则。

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

- 零依赖默认路径：纯正则 + 姓名词典，pip 即装即用
- 校验和验证（TCKN 校验位、IBAN mod-97、真实区号）减少误报
- 一致假名映射支持 LLM round-trip 后还原原值
- 五种掩码风格 + 自定义检测器接口

## 适用场景

- 在将用户文本送入 LLM 前掩码 PII，回答后还原
- 面向 KVKK/GDPR 的客服/聊天机器人数据脱敏
- 表单校验：独立调用校验和函数验证 TCKN/IBAN/电话

## 场景标签

 · 领域:数据隐私/NLP 工具

## 证据(README 行号)

> L3: **Find and mask personal data in Turkish text.** Names, T.C. Kimlik numbers, phone numbers, e-mail addresses and IBA
> L17: - **Zero dependencies** by default. Name detection with a Turkish NER model is an optional extra.
> L19: - **Built for LLM pipelines**: consistent pseudonyms (`[AD_1]`, `[AD_2]`) and a mapping to put the original values 

## 星数曲线

```mermaid
xychart-beta
    title "aarifnepz/turkpii 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15d470220681` · [字段定义](../../DATASET.md)*
