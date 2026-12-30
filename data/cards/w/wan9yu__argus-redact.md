# wan9yu/argus-redact

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/wan9yu/argus-redact) · [官网](https://gateway.agilist.cn) · 个人维护 · 中文 README

**发送给 LLM 前的本地 PII 假名化脱敏库**

在用户文本进入 AI 管道前做可逆假名化：三层本地检测（Rust 正则 → NER → 本地 LLM）覆盖 78 类 PII，以假名码替换原文并按消息级随机密钥保留 restore() 逆变换；支持中文等 8 种语言、按调用返回隐私风险分级报告，提供 fast/ner/auto 三档模式并给出各自延迟与部署形态建议。以 Python 包发布，核心引擎经 PyO3 用 Rust 实现。README 明确声明它是数据最小化辅助工具，非匿名化或合规认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层本地检测：regex → NER → 本地 LLM，PII 不出设备
- 每消息随机密钥的可逆假名化与 restore() 逆变换
- 78 类 PII、8 种语言包，中文支持最深（HanLP）
- 按调用返回隐私风险分级报告与延迟分档部署建议

## 适用场景

- 把含身份证/电话的文本脱敏后再发给 LLM 处理
- LLM 管道中做可逆假名化，收到回复后还原原文
- 评估某段文本分享给 AI 的隐私风险等级

## 场景标签

 · 领域:隐私/LLM 安全

## 证据(README 行号)

> L16: redacted, key = redact("张三的电话是13812345678，身份证号110101199003074610", names=["张三"], lang="zh", salt=42)
> L31: |🛡️|**Protected** — your PII never leaves your device|3-layer local detection: regex → NER → local LLM|
> L104: 78 PII types across 3 layers — from phone numbers to medical diagnoses, religious beliefs, political opinions. Def

## 星数曲线

```mermaid
xychart-beta
    title "wan9yu/argus-redact 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `717ed424796d` · [字段定义](../../DATASET.md)*
