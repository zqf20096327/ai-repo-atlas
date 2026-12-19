# barun-saha/slide-deck-ai

⭐ 380 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/barun-saha/slide-deck-ai) · [官网](https://barunsaha-slide-deck-ai.hf.space/) · 个人维护

**面向演示文稿创作者，用 LLM 生成并迭代 PowerPoint 幻灯片**

输入主题描述或 PDF 文件，由 LLM 生成结构化 JSON 幻灯片内容，经关键词搜索配图后用 python-pptx 组装为 PPTX，支持多轮追加指令修改并即时下载。提供 Streamlit 网页、Python API 与 CLI 三种使用方式。支持多家在线 LLM 服务（以 [前缀] 模型名格式指定）及经 Ollama 的本地离线生成；离线模式仍需联网抓取 Pexels 图片，模板文件需 git lfs 拉取。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主题/PDF 输入生成结构化 JSON 内容，python-pptx 组装 PPTX
- 多轮指令迭代修改幻灯片并保留指令历史
- 支持 Azure/OpenAI、Google、Anthropic、Cohere、SambaNova、Together AI、OpenRouter 多家在线服务及 Ollama 离线生成
- Streamlit 网页、Python API 与 CLI 三种使用入口

## 适用场景

- 输入一个主题快速生成完整演示文稿
- 把 PDF 文档转成幻灯片
- 在隐私敏感环境下用本地 Ollama 模型离线生成内容

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L24: **The workflow is simple:** Describe your topic, and let SlideDeck AI generate a complete **PowerPoint slide deck**
> L32: 1. **AI Content Generation:** Given a topic description, a Large Language Model (LLM) generates the *initial* slide
> L71: SlideDeck AI stands out by supporting a wide array of LLMs from several online providers—Azure/ OpenAI, Google, Sam

## 星数曲线

```mermaid
xychart-beta
    title "barun-saha/slide-deck-ai 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-19"]
    y-axis "stars" 378 --> 381
    line [380, 379, 380, 379, 380, 380]
```

2026-11-20 380 → 2026-12-19 380（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0a5c322bd245` · [字段定义](../../DATASET.md)*
