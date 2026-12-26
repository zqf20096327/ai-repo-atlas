# jakobmwang/digpdf

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jakobmwang/digpdf) · [官网](https://digpdf.com) · 个人维护

**面向 AI agent 与数据管道的 PDF 转 HTML 解析器**

digpdf 是一个文本层 PDF 解析器，将原生数字 PDF 转为保留阅读顺序、表格与样式的 HTML，并对含扫描、图表、公式或图片的页面打 data-visual 标记、可渲染为 PNG 供视觉模型使用。它将隐藏内容移出主文本流以防提示注入，无 OCR 功能，不做网络调用，CPU 或浏览器 WebAssembly 即可运行。提供 Python（预编译二进制，捆绑 PDFium）与 npm（WebAssembly）两种发行形式，以及浏览器在线试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 转保持阅读顺序、表格与样式的 HTML
- 标记需视觉模型的页面并渲染为 PNG
- 隐藏内容防提示注入处理
- 无 GPU、零依赖，本地运行无网络调用

## 适用场景

- 为 RAG 管道批量解析 PDF 文档
- 给 agent 提供结构化文档上下文并按需调用视觉模型
- 解析前清洗 PDF 中的隐藏文本以降低注入风险
- 在浏览器端本地解析 PDF，文件不上传

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **PDF to HTML for AI agents and ingestion pipelines**
> L10: `digpdf` is a text-layer parser designed to empower and offload your vision model for document understanding. It su

## 星数曲线

```mermaid
xychart-beta
    title "jakobmwang/digpdf 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-23 4 → 2026-12-26 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `75c4d551e52a` · [字段定义](../../DATASET.md)*
