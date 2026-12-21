# yfedoseev/pdf_oxide

⭐ 1,248 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/yfedoseev/pdf_oxide) · [官网](https://oxide.fyi) · 个人维护

**给开发者的 Rust 内核 PDF 工具库：提取文本/图像、转 Markdown、创建编辑**

以 Rust 为内核、提供 19 种语言绑定（Python、Go、JS/TS、C#、Java 等）的 PDF 工具集，功能覆盖文本与图像提取、Markdown/HTML 转换、PDF 创建与编辑（注释、表单、书签等）。附带 CLI 工具与 MCP server，供 AI 助手读取 PDF。README 声明在 3,830 个 PDF 的一致性语料上 100% 通过，并给出与其他提取库的基准对比及多种限制说明。支持 pip、cargo、npm、brew 等多渠道安装，提供 Linux/macOS/Windows 预编译 wheel。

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

- Rust 内核 + 19 种语言绑定，另含 CLI 与 MCP server
- 文本/图像提取、Markdown/HTML 转换、PDF 创建与编辑
- 3,830 个 PDF 一致性语料测试，Python 3.11–3.15 提供 Linux/macOS/Windows wheel
- 多渠道安装：pip、cargo、npm、brew、go get、Maven、gem、composer 等

## 适用场景

- 从 PDF 批量提取文本与图像用于数据处理流水线
- 把 PDF 文档转换为 Markdown/HTML 供下游系统读取
- 通过 MCP server 让 AI 助手读取本地 PDF 文件
- 程序化创建或编辑 PDF（注释、表单、书签）

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: A fast PDF library for text extraction, image extraction, and markdown conversion. A Rust core with bindings for **1
> L52: ### MCP Server (for AI assistants)
> L64: - **Complete** — Text extraction, image extraction, PDF creation, and editing in one library

## 星数曲线

```mermaid
xychart-beta
    title "yfedoseev/pdf_oxide 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1201 --> 1252
    line [1205, 1209, 1212, 1215, 1216, 1219, 1220, 1224, 1223, 1224, 1225, 1226, 1228, 1230, 1231, 1234, 1236, 1243, 1245, 1247, 1248]
```

2026-11-22 1,205 → 2026-12-21 1,248（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8b2bcbfa0310` · [字段定义](../../DATASET.md)*
