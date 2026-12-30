# master12coder/daiv-ai

⭐ 10 · Python · AGPL-3.0 · 推送 2026-06-22 · [GitHub](https://github.com/master12coder/daiv-ai) · 个人维护

**面向吠陀占星用户的 AI 排盘解读工具：天文计算+LLM 解读**

基于 Swiss Ephemeris（NASA JPL DE431、Lahiri ayanamsha）的吠陀占星工具，计算出生星盘、检测 157 种 Yoga、4 种 Dasha 体系、Dosha 分析、36-guna 配对，并生成含图表的 PDF 报告。计算引擎纯天文运算（零 AI），解读层通过 Ollama/Groq/Claude/OpenAI 后端注入 LLM 解释，可离线运行，支持印地语+英语双语输出。提供 CLI、Python 库、Web 与 Telegram 多种入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Swiss Ephemeris 精确星盘计算，与 LLM 解读分层架构
- 157 种 Yoga 检测、4 种 Dasha、16 分盘、Shadbala/Ashtakavarga
- LLM 后端可选 Ollama（本地免费）/Groq/Claude/OpenAI，也可纯计算无解读
- 'Pandit Ji Learning' 记录人工纠正并注入提示词规则

## 适用场景

- 生成个性化 kundali PDF 报告（14 章节、钻石盘、Dasha 甘特图）
- 婚配兼容度 Ashtakoot 36-guna 评分
- 查询每日指导、择吉日、每周 pooja 计划
- 本地 Ollama 离线运行保护出生数据隐私

## 场景标签

 · 领域:占星/生活娱乐工具

## 证据(README 行号)

> L5: **AI-powered Vedic astrology — Swiss Ephemeris precision + LLM interpretation**
> L29: - **LLM Interpretation** — Ollama (free/local), Groq (free), Claude, OpenAI
> L75: ├── engine/src/daivai_engine/     # Package 1: Pure computation (zero AI)

## 星数曲线

```mermaid
xychart-beta
    title "master12coder/daiv-ai 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2026-12-30 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `95114ef06648` · [字段定义](../../DATASET.md)*
