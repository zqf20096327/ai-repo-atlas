# fabriziosalmi/UglyFeed

⭐ 325 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/fabriziosalmi/UglyFeed) · [官网](https://fabriziosalmi.github.io/UglyFeed/) · 个人维护

**用 LLM 检索、聚合、改写并重新发布 RSS 订阅源**

面向个人与内容创作者的应用：抓取 RSS 源并按相似度聚合条目，调用 LLM API 改写、评估、过滤内容后输出 JSON，再转为合法 RSS XML，通过内置 HTTP 服务器、Web UI 下载或部署到 GitHub/GitLab 分发；支持翻译、多种预设 prompt 与事后内容审核。提供 Docker、PyPI 包、源码与 GitHub Actions 四种获取方式，配置经 config.yaml 管理，最终产出可直接被 RSS 阅读器订阅。作者声明仅供趣味、研究与学习用途。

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

- 检索、相似度聚合、LLM 改写、评估、RSS 输出的完整流水线
- 支持 OpenAI/Ollama/Groq/Anthropic/Gemini 等多种 API 与模型
- Streamlit Web UI 配置、脚本执行与 XML 查看/分发
- 输出可经 HTTP 服务器或 GitHub/GitLab 部署为公开 RSS URL

## 适用场景

- 为细分兴趣定制聚合多个来源的新闻订阅源
- 自动改写已有文章生成博客内容
- 将国际来源内容翻译改写为本地语言订阅源
- 汇总并摘要多个网站上的品牌提及

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: UglyFeed is a **simple** application designed to **retrieve**, **aggregate**, **filter**, **rewrite**, **evaluate** 
> L42: - OpenAI API (`gpt-3.5-turbo`, `gpt-4`, `gpt-4o`)
> L17: - 🖥️ Web UI based on Streamlit

## 星数曲线

```mermaid
xychart-beta
    title "fabriziosalmi/UglyFeed 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-09", "2026-12-16", "2026-12-21"]
    y-axis "stars" 322 --> 326
    line [324, 323, 324, 325, 325]
```

2026-11-22 324 → 2026-12-21 325（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `96e67508a95b` · [字段定义](../../DATASET.md)*
