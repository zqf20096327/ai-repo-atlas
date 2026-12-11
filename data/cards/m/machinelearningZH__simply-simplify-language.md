# machinelearningZH/simply-simplify-language

⭐ 51 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/machinelearningZH/simply-simplify-language) · 组织维护

**面向公共机构用 LLM 将德语行政文本改写为简易/易读语言**

苏黎世州开发的 Streamlit 原型：将德语行政文本改写为 Einfache Sprache 或 Leichte Sprache，逐句给出写作反馈，一键并行调用多个配置模型并打分比较草稿；zix 包按句长、RIX 可读性、常用词与 A1-B1 词汇重叠计算 -10 到 +10 的可理解性分并估计 CEFR 等级。通过 OpenRouter 接入模型，费用由用户账户承担；文本仅在浏览器会话内保留，可导出 Word。支持 uv/Make 本地运行与 Docker 部署，需注意仅提交公开非敏感数据并由人工复核结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Einfache Sprache 与 Leichte Sprache 两种改写目标
- One-Klick 并行运行所有配置模型并对各草稿打分
- zix 可理解性评分（-10~+10）与 CEFR 等级估计
- 结果可下载为 Word 文档，提示词可按机构指南调整

## 适用场景

- 将行政通知改写为简易德语以便公众理解
- 逐句获取源文本的写作改进反馈
- 并排比较多模型草稿并按可理解性评分挑选
- 为 Leichte Sprache 出版物准备待人工复核的初稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Rewrite German administrative texts in Einfache Sprache or Leichte Sprache,
> L9: models. The Canton of Zurich developed this Streamlit prototype.
> L75: - **Vereinfachen**: rewrites text in Einfache Sprache or Leichte Sprache.

## 星数曲线

```mermaid
xychart-beta
    title "machinelearningZH/simply-simplify-language 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-12 51 → 2026-12-11 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5be715dc6464` · [字段定义](../../DATASET.md)*
