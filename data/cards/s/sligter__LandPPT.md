# sligter/LandPPT

⭐ 3,668 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/sligter/LandPPT) · [官网](https://landppt.com) · 个人维护 · 中文 README

**基于 LLM 的 PPT 生成平台：文档或主题一键转演示文稿**

基于大语言模型的演示文稿平台，将「输入 → 大纲 → HTML 幻灯片 → 配图 → 讲稿 → 导出」整合为工作流：支持上传 PDF/Word/Excel/PowerPoint/Markdown/图片等文档（经 MarkItDown/MinerU 解析），并行生成 HTML 幻灯片，提供三源配图（本地图库/网络图库/AI 生成）、Tavily+SearXNG 深度研究、Edge-TTS 逐页讲解与 1080p 视频导出。提供 FastAPI Web 界面、OpenAI 兼容与 REST API、模板包工作流与多格式导出（PDF/HTML/PPTX/图片/DOCX/Markdown）。基础生成至少需要一个 AI Provider Key；本地默认 SQLite+内存缓存，生产推荐 Docker Compose 多服务编排。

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

- 主题或文档一键生成可编辑 HTML PPT，支持并行生成
- 多 AI 提供商：OpenAI/Claude/Gemini/Azure/OpenAI 协议接口/Ollama 本地模型，按角色路由模型
- 讲稿 + Edge-TTS 逐页讲解，可导出 1080p 讲解视频与多格式文件
- 快速模式模板包：AI 生成内容后自动匹配版式并填充 SVG

## 适用场景

- 把工作文档或报告快速转成演示文稿
- 生成带讲稿和配音的教学课件或讲解视频
- 通过 API 把 PPT 生成接入脚本或 n8n 自动化流程
- 用 Ollama 本地模型在离线环境生成演示文稿

## 场景标签

`语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: **一句话：** LandPPT 是基于大语言模型的智能演示文稿平台——输入主题或上传文档，自动生成可编辑的专业 PPT，并支持讲稿、讲解视频与多格式导出。
> L58: LandPPT 将「写大纲 → 做版式 → 配图 → 写讲稿 → 导出」整合成一条 AI 工作流：
> L73: - OpenAI GPT、Anthropic Claude、Google Gemini、Azure OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "sligter/LandPPT 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3645 --> 3669
    line [3649, 3651, 3652, 3651, 3650, 3648, 3647, 3650, 3651, 3653, 3654, 3649, 3653, 3651, 3654, 3655, 3659, 3660, 3664, 3667]
```

2026-11-13 3,649 → 2026-12-12 3,667（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `28b422c87357` · [字段定义](../../DATASET.md)*
