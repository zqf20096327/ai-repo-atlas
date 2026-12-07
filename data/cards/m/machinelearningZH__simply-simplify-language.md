# machinelearningZH/simply-simplify-language

⭐ 51 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/machinelearningZH/simply-simplify-language) · 组织维护

**苏黎世州政府的德语行政文本简化 LLM 应用**

苏黎世州（Canton of Zurich）开发的 Streamlit 原型：通过 OpenRouter 调用 LLM，将德语行政文本改写为 Einfache Sprache 或 Leichte Sprache，提供逐句写作反馈（Analysieren）、多模型并行改写对比（One-Klick）及 Word 导出。可读性由 zix 包评分（-10 到 +10，含 CEFR 等级估计），模型与推理参数经 config.yaml 配置。需 OpenRouter API key 与账户额度，文本提交会发送至 OpenRouter 及其路由的模型提供商，README 提示仅使用公开非敏感数据并人工复核。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模式：文本改写、逐句分析反馈、多模型并行改写对比
- ZIX 可理解性评分与 CEFR 语言等级估计
- config.yaml 自定义模型、reasoning_effort 与 provider 限制
- 本地 uv/Make 与 Docker 两种运行方式

## 适用场景

- 将政府机构的德语公文改写为简易语言版本
- 对比多个 LLM 生成的改写稿及其可读性得分
- 依据机构语言规范调整提示词规则

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Rewrite German administrative texts in Einfache Sprache or Leichte Sprache,
> L5: models. The Canton of Zurich developed this Streamlit prototype.
> L96: - **Vereinfachen** rewrites text using the selected language level and model.

## 星数曲线

```mermaid
xychart-beta
    title "machinelearningZH/simply-simplify-language 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-07 51 → 2026-12-07 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c81d1cba2923` · [字段定义](../../DATASET.md)*
