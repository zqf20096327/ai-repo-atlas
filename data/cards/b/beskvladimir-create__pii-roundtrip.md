# beskvladimir-create/pii-roundtrip

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/beskvladimir-create/pii-roundtrip) · [官网](https://pii-roundtrip.besk.tech) · 个人维护

**本地方案：发送文档给外部 LLM 前匿名化 PII，答后还原真实值**

提供可逆的本地 PII 匿名化：将俄文与英文（UK/US 格式）文档中的人名、证件号、地址、电话、IBAN 等替换为一致性占位符，映射存于加密本地 vault，LLM 返回后在本地还原原值。附带一个开源、可复现的既有 PII 工具基准，含 held-out 测试集与预注册规则。以 PyPI 包和 macOS/Windows 桌面应用提供，桌面应用内置模型、首次启动后可离线运行；README 同时披露俄文人名还原率未达其 99% 阈值的限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- anonymize/deanonymize 双向 API，占位符一致性映射与加密本地 vault
- 支持俄文与英文（UK/US 格式），首次下载模型后离线运行
- 内置 GLiNER 的安装变体（pii-roundtrip[gliner]）
- 附带对 Presidio、GLiNER Guard Omni、pii-guard 等工具的可复现基准

## 适用场景

- 把含个人数据的合同/信函/HR 文件发给 ChatGPT 等 LLM 时避免泄露
- 在 152-FZ/GDPR 场景下本地方案化处理敏感文档
- 评估与对比现有 PII 匿名化工具的泄漏率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Send documents to ChatGPT, Gemini or any other LLM without the names, ID numbers and addresses in them, and get th
> L54: pii-roundtrip replaces personal data in a document with consistent placeholders such as `[PERSON_1]` or `[NHS_1]`, 
> L22: clean, session = anonymize(text, "en-GB")   # names, NI, NHS, IBAN, email, phone, address -> [PERSON_2], [NHS_1] ..

## 星数曲线

```mermaid
xychart-beta
    title "beskvladimir-create/pii-roundtrip 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 23
    line [3, 6, 13, 14, 15, 16, 15, 19, 21, 22, 22]
```

2026-11-27 3 → 2026-12-30 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bb8d18f7a392` · [字段定义](../../DATASET.md)*
