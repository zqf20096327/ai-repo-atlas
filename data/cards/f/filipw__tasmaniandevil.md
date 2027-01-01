# filipw/tasmaniandevil

⭐ 13 · C# · MIT · 推送 2026-12-12 · [GitHub](https://github.com/filipw/tasmaniandevil) · [官网](https://filipw.github.io/tasmaniandevil/) · 个人维护

**.NET 开发者的上下文感知 PII 检测与去标识化库**

Microsoft Presidio 的 C# 移植与改编，以 NuGet 包分发。识别器携带真实校验和验证（Luhn、IBAN mod-97、Verhoeff 等），并结合上下文词打分：能自证的值全置信度报告，模糊形态需邻近上下文词（词干化、大小写折叠、复合词内匹配）抬升过阈值。操作符管道支持 replace/redact/mask/hash/encrypt 等匿名化操作，encrypt/decrypt 可逐字节往返还原；覆盖纯文本、JSON（按点路径）、CSV 与批量 API，检测失败时抛异常而非返回看似已脱敏的文本。核心引擎零模型离线运行，可选 ONNX add-on 接入 GLiNER 多语言 NER 检测 PERSON/LOCATION 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 校验和验证+上下文感知打分的检测机制，而非纯正则
- encrypt/decrypt 可逆去标识化，逐字节往返还原
- JSON/CSV/批量脱敏保留数据结构，字段名作为检测上下文
- 可选 ONNX add-on 接入 GLiNER 多语言 NER（mDeBERTa-v3 backbone）

## 适用场景

- 在 .NET 应用中对日志、文本做 PII 检测与匿名化
- 对 JSON/CSV 结构化数据按路径/列进行脱敏
- 需要可逆脱敏、事后还原原文的数据共享场景
- 通过 ONNX NER 补充人名/地名/组织名等正则无法覆盖的实体

## 场景标签

 · 领域:隐私保护/数据安全

## 证据(README 行号)

> L36: - **Offline core + an optional ML reach.** The whole engine runs with zero models. When you *want*
> L164: `TasmanianDevil.Onnx` adds **PERSON / LOCATION / ORGANIZATION / DATE_TIME** span detection - the entity
> L166: multilingual out of the box. It registers as an ordinary recognizer, so its spans flow through the

## 星数曲线

```mermaid
xychart-beta
    title "filipw/tasmaniandevil 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0b7427fdf33f` · [字段定义](../../DATASET.md)*
