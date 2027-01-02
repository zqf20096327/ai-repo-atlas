# eduardperreca/undoc

⭐ 21 · Elixir · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/eduardperreca/undoc) · 个人维护

**供 LLM 读取的文档转 Markdown 的纯 Elixir 库**

以纯 Elixir 实现的文档转 Markdown 库，是 Microsoft MarkItDown 的移植：将 PDF、Word、PowerPoint、Excel、OpenDocument、邮件、EPUB、HTML、RSS 等格式转为 LLM 可读的 Markdown，无 Python、无 NIF、无外部程序依赖。提供 Elixir 库函数与 escript 命令行两种用法，支持分页转换、通过回调函数接入 OCR 处理图片、zip 炸弹与 XML 实体防护（默认上限 256 MiB）。面向需要为 RAG 或 LLM 输入准备文档的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Elixir 实现，无 Python、无 NIF、无外部程序依赖
- 支持 20 余种格式：PDF/DOCX/PPTX/XLSX/EPUB/HTML/邮件/RSS/CSV 等
- 通过 :images 回调接入 OCR 或模型，使扫描件可读
- 面向不可信文档的安全防护：zip 炸弹检测、拒读 XML 实体、不发起网络请求

## 适用场景

- 为 RAG 管道把企业文档批量转为 LLM 可读的 Markdown
- 在 Phoenix LiveView 上传流程中直接解析用户文档
- 用命令行把 docx/pptx 报告转成 md 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Markdown that an LLM can read. A port of Microsoft's
> L78: - Documents for RAG

## 星数曲线

```mermaid
xychart-beta
    title "eduardperreca/undoc 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 21
    line [7, 15, 20, 20]
```

2026-12-30 7 → 2027-01-02 20（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `23c49d2e4b5f` · [字段定义](../../DATASET.md)*
