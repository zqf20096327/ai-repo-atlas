# opendataloader-project/langchain-opendataloader-pdf

⭐ 65 · Python · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/opendataloader-project/langchain-opendataloader-pdf) · 组织维护

**给 RAG 开发者的 OpenDataLoader PDF 的 LangChain 文档加载器**

为 LangChain 生态提供 OpenDataLoader PDF 解析引擎的 document loader：将 PDF 拆分为带页码元数据的结构化 Document 对象，供 RAG 管道使用。基于 XY-Cut++ 算法处理多栏阅读顺序，支持表格结构提取、text/markdown/json/html 输出、按页拆分、密码保护 PDF、指定页提取、敏感信息脱敏（邮箱/电话/信用卡替换为占位符），并内置提示注入过滤。默认纯规则提取、100% 本地运行无需 GPU；复杂文档可选 hybrid 模式路由到 docling-fast 后端服务器。要求 Python 3.11+ 与系统 PATH 中的 Java 11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- XY-Cut++ 算法处理多栏布局的阅读顺序，表格结构保留
- 内置提示注入过滤（隐藏文本、页外内容、不可见图层）
- 100% 本地规则提取，无需 GPU，文档不出本机
- 可选 hybrid 模式将复杂页路由到 docling-fast 后端

## 适用场景

- 为 RAG 管道批量解析单文件、多文件或整个目录的 PDF
- 解析政府/法律类带结构标签的 Tagged PDF
- 解析含敏感信息（邮箱/电话/IP/信用卡）的文档前做脱敏
- 对表格、扫描页等复杂文档用 hybrid 模式提高解析质量

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: LangChain document loader for OpenDataLoader PDF — parse PDFs into structured `Document` objects for RAG pipelines.
> L17: - **100% local** — No cloud APIs, your documents never leave your machine
> L23: - Java 11+ available on system `PATH`

## 星数曲线

```mermaid
xychart-beta
    title "opendataloader-project/langchain-opendataloader-pdf 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-18"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-12-12 65 → 2026-12-18 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3143606bf09c` · [字段定义](../../DATASET.md)*
