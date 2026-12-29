# latarq527-gif/pdf-to-visuals

⭐ 3 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/latarq527-gif/pdf-to-visuals) · 个人维护

**浏览器内 PDF/DOCX/PPTX 转摘要、思维导图、信息图等 10+ 输出**

单 HTML 文件的浏览器端工具：解析 PDF（pdf.js）、DOCX（mammoth）、PPTX（JSZip）后在页面内渲染结构化摘要、思维导图、信息图、一页纸报告、学习指南、闪卡、测验、幻灯片、音频脚本、数据表与引文表等输出，可下载为 PNG/PDF/Markdown/CSV。默认无 key 本地模式，全部处理在页面内完成、文档不上传；可选粘贴 Gemini 或 Groq API key 走模型生成路径。阿拉伯 RTL 优先，逐行引文需为原文连续子串，否则标记未支持。仅支持有文本层的文档，扫描件需先 OCR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件、无服务器无上传，全部处理在浏览器内完成
- 13 类输出：摘要、思维导图、信息图、闪卡、测验、幻灯片、数据表等
- 逐条引文校验：仅当输出为原文连续子串才标注页码，否则标记未支持
- 本地模式零网络调用；可选 Gemini/Groq key 分块分析全文

## 适用场景

- 在不上传文档的前提下为 PDF 生成学习资料与复习卡片
- 为阿拉伯语 RTL 文档生成带引文的结构化摘要
- 把 Word/PowerPoint 内容转成可打印的一页纸与信息图

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: No server, no upload, no build step, no account. One HTML file. Built Arabic-first: right-to-left layout, Arabic-Ind
> L51: 2. Optional: paste a Gemini API key (free tier) and press generate for a model-written structure. The key is stored
> L68: |No key|none|Local extraction. No network call at all.|

## 星数曲线

```mermaid
xychart-beta
    title "latarq527-gif/pdf-to-visuals 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e11f5b0e53f5` · [字段定义](../../DATASET.md)*
