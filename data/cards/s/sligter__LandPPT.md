# sligter/LandPPT

⭐ 3,677 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/sligter/LandPPT) · [官网](https://landppt.com) · 个人维护 · 中文 README

**面向内容创作者的 LLM 文档转 PPT 生成平台**

基于 FastAPI 的演示文稿生成平台：用户输入主题或上传 PDF/DOCX/PPTX/Markdown 等文档，经大纲编辑、模板匹配后生成可编辑的 HTML/SVG 幻灯片，并支持演讲稿生成、逐页配音、讲解视频导出与 PPTX/PDF/图片等多格式导出。生成流程按角色（大纲/幻灯片/编辑/讲稿）分别指定模型；提供标准（HTML）与快速（SVG 模板包）双模式。可通过源码、Docker Compose、单容器或 Railway 部署；MCP 服务与 OpenAI 兼容接口供智能体自动化调用。视频导出需 ffmpeg，PPTX 模板包渲染依赖 LibreOffice 渲染器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 pdf/docx/pptx/md 等多格式文档解析（基于 MarkItDown）
- 标准 HTML 模式与快速 SVG 模板包模式两种生成路径
- 按角色路由多个 AI 模型，支持 OpenAI/Claude/Gemini/Ollama 等
- 内置 Streamable HTTP MCP 服务与 OpenAI 兼容 API

## 适用场景

- 把一篇文档快速转成可编辑的演示文稿
- 给生成的 PPT 逐页配讲稿和配音导出讲解视频
- 从现有 pptx 模板复刻版式批量制作幻灯片
- 通过 MCP 让智能体自动完成生成与导出流程

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: 基于大语言模型的演示文稿生成平台：输入主题或上传文档，生成可编辑的 HTML / SVG 幻灯片，并支持演讲稿、逐页配音、讲解视频与多格式导出。
> L55: - **多模型与按角色路由**：支持 OpenAI、Anthropic Claude、Google Gemini、Azure OpenAI、Ollama 以及兼容 OpenAI 协议的接口（DeepSeek、Moonshot、Qw

## 星数曲线

```mermaid
xychart-beta
    title "sligter/LandPPT 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3649 --> 3680
    line [3653, 3651, 3654, 3655, 3659, 3660, 3664, 3667, 3668, 3667, 3670, 3671, 3673, 3672, 3673, 3674, 3675, 3677, 3678, 3677]
```

2026-12-01 3,653 → 2026-12-30 3,677（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1beb4869632a` · [字段定义](../../DATASET.md)*
