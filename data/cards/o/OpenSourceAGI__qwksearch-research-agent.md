# OpenSourceAGI/qwksearch-research-agent

⭐ 80 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/OpenSourceAGI/qwksearch-research-agent) · [官网](https://qwksearch.com) · 个人维护

**面向研究者的网络搜索与文本抽取工具集：搜索、引用、摘要有出处**

一个 Web 研究 Agent 平台，包含多个模块：STREAM 提供 100+ 站点跨 10 类别的搜索、文章/PDF/YouTube 预览与 APA 引用摘要、追问生成；REASON 是基于 Lexical 的富文本研究编辑器，支持嵌套文档树、AI 改写、团队协作与 Google Docs 导入导出；Tractor 负责正文抽取、YouTube 字幕、PDF 转 HTML 与引用元数据识别。以 monorepo 形式发布十余个 npm 包，提供 Tauri 桌面端、浏览器扩展与 VS Code 扩展，可部署到 Cloudflare Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STREAM 搜索支持 100+ 站点、10 个类别与文件上传问答
- Tractor 集成 Readability/Mercury 算法与 100+ 站点适配器做正文抽取
- PDF 转 HTML 支持 Cloudflare Workers/serverless/浏览器环境，可选 granite-docling OCR
- 提供 qwksearch-mcp-server，将搜索/抽取/渲染作为 MCP 工具暴露

## 适用场景

- 读长文前先抽取要点、生成 APA 引用与摘要
- 监控某研究方向的文献并按主题模型组织知识库
- 在编辑器侧边栏提出带引用的研究问题
- 给 Claude Desktop 等客户端接入网络搜索工具

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L52: - 🔍 **Web Search** - 100+ popular sites search across 10 categories: Web Search, Academic, Videos, Images, Files, N
> L54: - 🤖 **Choice of Language Model** - Claude, GPT, Gemini, Grok, Llama, Chinese LLMs, etc
> L79: 1. **Main Content Detection**: Extract the main content from a URL by combining Mozilla Readability and Postlight M

## 星数曲线

```mermaid
xychart-beta
    title "OpenSourceAGI/qwksearch-research-agent 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-18", "2026-12-04", "2026-12-05"]
    y-axis "stars" 76 --> 81
    line [77, 78, 79, 80, 80]
```

2026-11-02 77 → 2026-12-05 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `8997d12192f0` · [字段定义](../../DATASET.md)*
