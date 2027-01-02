# yfedoseev/pdf_oxide

⭐ 1,263 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/yfedoseev/pdf_oxide) · [官网](https://oxide.fyi) · 个人维护

**给开发者的多语言 PDF 处理库：文本/图片提取、Markdown 转换与 PDF 编辑**

以 Rust 为核心、提供 19 种语言绑定的 PDF 工具库，功能覆盖文本与布局提取、图片提取、Markdown/HTML 转换、PDF 创建与编辑（标注、表单、书签、链接），另附 CLI 工具与面向 AI 助手的 MCP 服务器。基准基于 3,830 个一致性测试 PDF 报告数据，README 同时给出了基准语料构成、长文档场景、真实文档面板的局限说明。分发覆盖 PyPI、Crates.io、npm、Homebrew、Cargo 及各语言包管理器，MIT/Apache-2.0 双许可。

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

- Rust 核心 + 19 种语言绑定（Python/Go/JS/C#/Java 等）及 CLI、MCP 服务器
- 文本/图片提取、Markdown 与 HTML 转换、PDF 创建与编辑集成于一个库
- 在 3,830 个一致性测试 PDF 上报告 100% 通过率，并附基准方法与局限说明
- 支持区域级（within 坐标）提取与按文档类型预设的提取 profile

## 适用场景

- 为 LLM 流水线批量把 PDF 转成 Markdown/文本
- 从 PDF 中提取图片、表单字段、书签等结构化内容
- 通过 MCP 服务器让 AI 助手读取和处理 PDF 文档
- 在多种语言的项目中统一使用同一 PDF 处理核心

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: A fast PDF library for text extraction, image extraction, and markdown conversion. A Rust core with bindings for **1
> L52: ### MCP Server (for AI assistants)
> L64: - **Complete** — Text extraction, image extraction, PDF creation, and editing in one library

## 星数曲线

```mermaid
xychart-beta
    title "yfedoseev/pdf_oxide 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1220 --> 1265
    line [1224, 1223, 1224, 1225, 1226, 1228, 1230, 1231, 1234, 1236, 1243, 1245, 1247, 1248, 1249, 1253, 1256, 1257, 1258, 1259, 1262, 1262]
```

2026-12-04 1,224 → 2027-01-02 1,262（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b08a0eb22de6` · [字段定义](../../DATASET.md)*
