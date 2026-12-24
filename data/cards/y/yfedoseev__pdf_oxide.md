# yfedoseev/pdf_oxide

⭐ 1,253 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/yfedoseev/pdf_oxide) · [官网](https://oxide.fyi) · 个人维护

**给 Python/Rust 等 20 种语言开发者的 PDF 提取/生成/编辑工具库**

以 Rust 为核心的 PDF 工具库，提供文本与图像提取、Markdown/HTML 转换、PDF 创建与编辑功能，并附带 CLI 工具与面向 AI 助手的 MCP server。核心机制是单一 Rust 实现配 19 种语言绑定（pip/npm/gem/go get 等分发），README 给出在 3,830 个 PDF 一致性语料上的基准数据，并单独报告真实文档面板的结果与局限（文本忠实度排名、长文档场景下其他引擎更快）。预编译 wheels 覆盖 Linux/macOS/Windows，Python 支持 3.11–3.15。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 核心 + 19 种语言绑定（Python/Go/JS/C#/Java 等），另提供 CLI 与 MCP server
- 支持文本/图像提取、Markdown 与 HTML 转换、PDF 创建、注释与表单字段编辑
- 提供按文档类型预调的提取配置（ExtractionProfile）与区域限定提取 API
- README 附 3,830 文件一致性语料与真实文档面板两套基准，并声明其局限

## 适用场景

- 从 PDF 批量提取文本、图片或转换为 Markdown 供后续处理
- 在 Python/Rust 项目中创建或编辑 PDF（注释、表单、书签）
- 通过 MCP server 让 AI 助手读取和检索本地 PDF 文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: A fast PDF library for text extraction, image extraction, and markdown conversion. A Rust core with bindings for **1
> L52: ### MCP Server (for AI assistants)
> L65: - **Multi-platform** — 20 languages (Rust core + 19 bindings: Python, Go, JS/TS, C#/.NET, Java, Kotlin, Scala, Cloj

## 星数曲线

```mermaid
xychart-beta
    title "yfedoseev/pdf_oxide 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1208 --> 1257
    line [1212, 1215, 1216, 1219, 1220, 1224, 1223, 1224, 1225, 1226, 1228, 1230, 1231, 1234, 1236, 1243, 1245, 1247, 1248, 1249, 1253]
```

2026-11-25 1,212 → 2026-12-24 1,253（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e93b9a061f8` · [字段定义](../../DATASET.md)*
