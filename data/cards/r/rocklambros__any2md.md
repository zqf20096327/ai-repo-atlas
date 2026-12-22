# rocklambros/any2md

⭐ 24 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rocklambros/any2md) · 个人维护

**为 RAG 管线把多格式文档转成规范 Markdown**

any2md 是一个 Python CLI 与库，读取 PDF、DOCX、PPTX、XLSX、HTML、URL 和纯文本，输出带固定 YAML frontmatter 的 Markdown，面向下游检索增强（RAG）管线。frontmatter 遵循 SAGE 兼容模式，含 SHA-256 的 content_hash 用于缓存失效，标题层级保证从 H1 开始不跳级。提供两条安装路径：默认轻量路径约 50 MB 依赖、无 ML 模型；high-fidelity 路径引入 Docling 与约 2 GB 模型，支持复杂表格与扫描件 OCR，速度为 3–10 倍慢。PPTX/XLSX 仅在 high-fidelity 路径可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定 YAML frontmatter 契约（SAGE 兼容）与确定性 content_hash
- 标题层级保证（单一 H1、不跳级），利于按标题分块
- Docling 高保真路径处理多栏 PDF、复杂表格与 OCR 扫描件
- 输出 token 估算与推荐分块级别（h2/h3）启发式

## 适用场景

- 把异构文档库统一转为嵌入管线可用的 Markdown 语料
- 转换含复杂表格的财报 PDF 并保留表格结构
- 抓取网页正文并去导航/页脚杂讯后入库

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Convert PDFs, DOCX, PowerPoint (PPTX), Excel (XLSX), HTML, URLs, and plain text into structured, machine-consumable 
> L20: any2md ingests heterogeneous source documents and emits Markdown with a fixed YAML frontmatter contract. The frontm
> L74: If your pipeline already consumes element-typed JSON, `unstructured.io` is the better fit. If you need layout-preci

## 星数曲线

```mermaid
xychart-beta
    title "rocklambros/any2md 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bbb112d07ad9` · [字段定义](../../DATASET.md)*
