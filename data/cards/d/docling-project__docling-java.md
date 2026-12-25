# docling-project/docling-java

⭐ 145 · Java · MIT · 推送 2026-12-23 · [GitHub](https://github.com/docling-project/docling-java) · [官网](https://docling-project.github.io/docling-java/) · 组织维护

**Java 开发者使用的 Docling 文档解析 API**

为 Java 平台提供的 Docling 访问层，包含多个 Maven 工件：docling-core 处理文档表示数据类型，docling-serve-api 提供与 Docling Serve 后端交互的框架无关 API，docling-serve-client 基于 Java HttpClient 与 Jackson 实现连接端点，docling-testcontainers 以 Docker 容器方式运行 Docling 供测试，docling-bom 统一各工件版本。文档转换需依赖 Docling Serve 后端执行。由 IBM Research Zurich 的 AI for knowledge 团队发起，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持解析 PDF、DOCX、PPTX、XLSX、HTML、音频与图像等多种文档格式
- 提供 DoclingDocument 统一表示格式与 Markdown/HTML/DocTags/JSON 导出
- 集成 LangChain4j，支持 OCR 与 GraniteDocling 视觉语言模型
- 提供 Testcontainers 模块以 Docker 运行 Docling

## 适用场景

- 在 Java 应用中调用 Docling 将 PDF/DOCX 等文档转为结构化文本
- 为 RAG 流水线准备文档解析环节
- 用 Testcontainers 在集成测试中运行 Docling

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: This is the repository for Docling Java, a Java API for using Docling.
> L41: - `docling-core`: Java API for working with the data types used by Docling for document representation (see Docling
> L42: - `docling-serve-api`: Java API for interacting with a Docling Serve backend. It's framework‑agnostic.

## 星数曲线

```mermaid
xychart-beta
    title "docling-project/docling-java 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 143 --> 146
    line [144, 145, 144, 145, 145]
```

2026-11-26 144 → 2026-12-25 145（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ddc5326be300` · [字段定义](../../DATASET.md)*
