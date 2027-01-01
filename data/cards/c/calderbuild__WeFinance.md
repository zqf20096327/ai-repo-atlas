# calderbuild/WeFinance

⭐ 132 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/WeFinance) · [官网](https://anna.partners/store/@calderbuild/wefinance) · 个人维护 · 中文 README

**面向个人与小微商户的票据识别与理财助手**

WeFinance 是一个 AI 个人理财助手：用户拍摄账单照片，GPT-4o Vision 将其转为结构化交易数据，系统在此之上提供预算追踪、对话式财务问答、带决策理由的投资建议（规则引擎+LLM 混合）与自适应阈值的异常消费检测。支持多行支付截图逐行提取、PDF/Excel 导入、中英双语。作者自测 10 张票据 72 笔交易全部识别正确，并提示样本量小仅作 sanity check。提供 Streamlit 自托管与 Anna App Store 两种使用方式，需自备 OpenAI 兼容 API key。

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

- GPT-4o Vision 票据识别，多行截图按行提取交易
- 规则引擎+LLM 混合的可解释投资建议
- 自适应阈值的异常消费检测与商户现金流画像
- 支持图片/PDF/Excel 导入，中英双语切换

## 适用场景

- 拍照录入纸质账单并自动追踪预算
- 用自然语言询问自己的消费情况
- 小微商户分析客户集中度与现金流趋势
- 检测异常支出以防欺诈

## 场景标签

`OCR` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: > AI personal finance assistant. Take a photo of a bill and a vision LLM turns it into structured transactions, then
> L23: WeFinance uses GPT-4o Vision to read bills directly, then layers a conversational advisor, explainable investment s

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/WeFinance 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 132, 132]
```

2026-12-16 131 → 2027-01-01 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `978692c4cf78` · [字段定义](../../DATASET.md)*
