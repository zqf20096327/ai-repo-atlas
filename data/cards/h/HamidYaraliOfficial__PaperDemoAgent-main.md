# HamidYaraliOfficial/PaperDemoAgent-main

⭐ 4 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/HamidYaraliOfficial/PaperDemoAgent-main) · 个人维护

**为科研用户把论文转成可运行的演示/幻灯/图表**

读取 arXiv ID/URL/本地 PDF/原始文本形式的论文，分析论文类型后路由到 13 个专用技能之一，在 Research-Build-Polish-Validate 循环中生成 11 种输出：Gradio/Streamlit 应用、HTML/PPT/Beamer 演示、项目页/README/博客、Mermaid/Cytoscape/Graphviz 图表。通过 6 家 LLM 提供商的 API key 或 Claude Code/Gemini CLI 凭证驱动，提供 CLI、Gradio Web UI 与 Python API。Graphviz 与 LaTeX 输出需要额外安装系统依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种输出格式分 4 大类（app/presentation/page/diagram），含 13 个路由技能
- 6 家提供商：Anthropic、OpenAI、Gemini、DeepSeek、Qwen、MiniMax，支持 Claude Code/Gemini CLI 凭证自动检测
- 15 个生成工具含 PDF 页面/图表/表格提取，v0.4.0 起 PDF 页默认输出 SVG
- Gradio UI 提供进度流、文件预览、ZIP 下载与一键打开

## 适用场景

- 为自己的论文一键生成项目主页或博客文章
- 把论文转成 Beamer/LaTeX 或 HTML 演示幻灯
- 为模型/算法类论文生成可运行的 Gradio 或 Streamlit 演示
- 从论文 PDF 提取图表并生成交互式架构图

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L75: Paper Demo Agent reads a paper, classifies its contribution, routes it to a specialized skill, and generates one of
> L86: - 6 providers: Anthropic, OpenAI, Gemini, DeepSeek, Qwen, and MiniMax
> L92: 1. Parse the source from arXiv, URL, local PDF, or raw text.

## 星数曲线

```mermaid
xychart-beta
    title "HamidYaraliOfficial/PaperDemoAgent-main 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1454777af291` · [字段定义](../../DATASET.md)*
