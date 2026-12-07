# unitedrhino/docling

⭐ 114 · Go · MIT · 推送 2026-11-20 · [GitHub](https://github.com/unitedrhino/docling) · [官网](https://www.unitedrhino.com/) · 组织维护 · 中文 README

**为 RAG/LLM 场景解析文档的纯 Go 单二进制库**

纯 Go 实现的文档解析库，将 PDF、DOCX、PPTX、XLS/XLSX、EPUB、CHM、HTML、Markdown、EML、图片、CAD 图纸、GLB 三维模型等格式解析为统一的 DoclingDocument 结构（对齐 Docling Core 1.10.0 协议），输出 Markdown、HTML、JSON、content_list 及分块结果，为 RAG 切片与向量化提供文档摄入层。架构上规则引擎覆盖结构化内容，扫描页/图片表格/公式密集页通过 OCRHook/PDFVisualHook 路由给多模态大模型，失败回退纯 Go 结果。提供 Go API 与 CLI，单二进制零外部依赖；纯 Go 路径在扫描件密集、复杂版面场景有明确的能力边界，README 建议此类场景使用 Python 官方 Docling。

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

- 12+ 种格式统一解析为 Docling Core 1.10 协议的 Markdown/JSON/content_list
- 识别类任务收敛为一个可选大模型钩子接口（OCRHook/PDFVisualHook），失败回退纯 Go 结果
- 表格还原、多栏阅读顺序、图表数据回填由规则引擎完成，单二进制零外部服务
- 提供 CLI（含 --ocr 大模型增强模式）与可直接运行的 examples 回归样例

## 适用场景

- 把 PDF/Office/邮件等文档批量入库做 RAG 切片和向量化
- 在 CI、边缘节点等无法部署 Python 模型服务的环境解析文档
- 扫描件与图片表格通过挂载 OpenAI 兼容多模态模型做 OCR 增强
- 解析 CAD 图纸与 GLB 三维模型并提取结构化属性

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: `docling` 将 PDF、DOC/DOCX、PPTX、BIFF8 XLS/XLSX、EPUB、CHM、CSV、HTML、Markdown、AsciiDoc、EML 邮件、图片、纯文本、CAD 图纸(DWG/DXF)与 GLB 
> L59: - 🧠 **现代混合架构**:规则引擎覆盖结构化内容,扫描件、图片表格、公式密集页自动按页路由给大模型(`OCRHook`/`PDFVisualHook`)——把模型用在刀刃上,而不是每个页面
> L279: `--ocr` 同时挂载逐字 OCR 与结构化视觉两个钩子:扫描页/乱码页/图片表格/公式密集页自动送模型,识别失败自动回退纯 Go 结果,页数预算防失控。任意 OpenAI 兼容多模态模型(vLLM、GLM、Qwen-VL 等

## 星数曲线

```mermaid
xychart-beta
    title "unitedrhino/docling 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 56 --> 119
    line [61, 77, 81, 83, 84, 87, 88, 90, 92, 94, 95, 96, 98, 99, 101, 103, 104, 105, 106, 107, 110, 111, 113, 114, 114]
```

2026-11-07 61 → 2026-12-07 114（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d628970f5bc8` · [字段定义](../../DATASET.md)*
