# Lazaro549/meli-seller-copilot

⭐ 4 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Lazaro549/meli-seller-copilot) · [官网](https://lazaro549.github.io/Portfolio/) · 个人维护

**面向 Mercado Libre 卖家的产品分析与定价建议 AI 助手**

接入 Mercado Libre API（OAuth 2.0）与多 LLM 后端的 CLI/Python 库，为卖家生成产品表现分析、数据驱动的定价建议、竞争情报与可执行建议。内置 ProductAnalyst agent，通过 tool-use 循环让 LLM 调用商品查询等工具，要求结论基于工具数据而非编造数字。提供 mock 模式：不消耗 LLM 额度，用真实 MeLi 数据加模板生成确定性报告。以 Python 源码形式分发，需自行配置 .env 与 API key。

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

- LLM tool-use 循环 + MeliClient（OAuth 2.0、商品查询/搜索）
- mock 模式零额度生成确定性结构化报告
- 支持 Anthropic / OpenAI / Groq 多后端切换
- LLM 报错（额度/鉴权/限流）时输出友好提示与建议

## 适用场景

- 分析自己店铺商品的表现与定位
- 获取基于竞品数据的定价建议
- 没有 LLM 额度时用 mock 模式离线生成报告

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI-powered copilot for Mercado Libre sellers.
> L33: |**LLMClient**|Anthropic / OpenAI / Groq con tool-use loop|

## 星数曲线

```mermaid
xychart-beta
    title "Lazaro549/meli-seller-copilot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-03 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3639843b70e8` · [字段定义](../../DATASET.md)*
