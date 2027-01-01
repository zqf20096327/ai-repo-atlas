# neretj/pii-firewall

⭐ 11 · Python · 推送 2026-12-29 · [GitHub](https://github.com/neretj/pii-firewall) · 个人维护

**为 LLM 应用提供 PII 检测、匿名化与回复还原的防火墙库**

Python 库，在消息发送给 LLM 提供商前拦截敏感数据（姓名、邮箱、SSN 等），替换为可逆假名 token，收到回复后再将真实值还原给用户，保持对话上下文。提供 regex/Presidio/hybrid/gliner/transformers 等 6 种检测后端，6 种处置动作，内置 healthcare/finance/legal/generic 四种领域 profile，支持 7 国 ID 模式与自动语言检测，附带 vault、GDPR 遗忘权与 TTL 机制，支持流式回复的实时还原。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可逆假名流程：Detect → Anonymize → Rehydrate
- 6 种检测后端与 6 种处置动作（假名/掩码/哈希/泛化/删除/保留）
- 4 个领域 profile 与 7 国 ID 模式、自动语言检测
- regex 后端零依赖且无需 ML 模型

## 适用场景

- 医疗聊天机器人中保护患者身份信息后再调用 LLM
- 客服工单自动化时避免 IBAN、卡号、邮箱暴露给模型
- 合同文本通过 LLM 分析前对当事人与日期做假名化

## 场景标签

 · 领域:LLM 隐私/数据安全中间件

## 证据(README 行号)

> L9: **Stop leaking PII into LLM APIs without breaking conversation context.**
> L11: PII Firewall intercepts sensitive data before it reaches OpenAI, Anthropic, or any model provider, then restores it

## 星数曲线

```mermaid
xychart-beta
    title "neretj/pii-firewall 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `54440548f80d` · [字段定义](../../DATASET.md)*
