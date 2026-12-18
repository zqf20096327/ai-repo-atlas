# fabriziosalmi/UglyFeed

⭐ 325 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/fabriziosalmi/UglyFeed) · [官网](https://fabriziosalmi.github.io/UglyFeed/) · 个人维护

**用 LLM 抓取、聚合、改写并重新发布 RSS 源的应用**

面向个人与研究用途的内容流水线：检索 RSS 源、按相似度聚合条目、调用 LLM API 改写与翻译内容、保存为 JSON 再转成合法 RSS/XML，并通过 HTTP 服务器或 GitHub/GitLab 部署对外提供最终 feed；附带 Streamlit Web UI、内容评估脚本与简单后过滤审核。README 声明仅供娱乐、研究与学习用途，并在免责声明中提示改写可能生成误导性内容。提供 Docker、PyPI 包与源码三种获取方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS 检索→相似度聚合→LLM 改写→JSON 转 RSS→HTTP 服务完整流水线
- 支持多类 LLM API（OpenAI/Ollama/Groq/Anthropic/Google Gemini），可接自建 OpenAI 兼容服务
- Streamlit Web UI 配置、运行脚本与部署到 GitHub/GitLab
- 内置内容评估脚本与简单后过滤审核

## 适用场景

- 把多个信息源聚合改写成自己定制的新闻源
- 自动改写文章生成博客内容
- 将外文内容翻译改写后订阅阅读
- 为假新闻检测研究生成改写数据集

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: UglyFeed is a **simple** application designed to **retrieve**, **aggregate**, **filter**, **rewrite**, **evaluate** 
> L11: - ✨ Rewrite content using LLM API
> L17: - 🖥️ Web UI based on Streamlit

## 星数曲线

```mermaid
xychart-beta
    title "fabriziosalmi/UglyFeed 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 322 --> 326
    line [324, 323, 324, 325, 325]
```

2026-11-19 324 → 2026-12-18 325（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e4bc321e36f5` · [字段定义](../../DATASET.md)*
