# yfedoseev/pdf_oxide

⭐ 1,256 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/yfedoseev/pdf_oxide) · [官网](https://oxide.fyi) · 个人维护

**面向多语言开发者的 Rust 核心 PDF 解析/生成/编辑工具库**

以 Rust 为核心的 PDF 工具库，提供文本提取、图像提取、Markdown/HTML 转换、PDF 创建与编辑功能，通过绑定支持 19 种语言（Python、Go、JS/TS、C#、Java 等），并附带 CLI 工具与 MCP server。性能数据基于 3,830 个 PDF 一致性语料（多为 PDF/A 小文件），README 同时给出真实文档面板上的独立测量结果并说明各口径局限。Python 3.11–3.15 提供 Linux/macOS/Windows 预编译 wheel，MIT/Apache-2.0 双许可。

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

- Rust 核心 + 19 种语言绑定，另提供 CLI 与 MCP server
- 功能覆盖文本/图像提取、PDF 创建、编辑（注释/表单/书签）
- 在 3,830 个一致性测试 PDF 上报告 100% 通过率
- 支持区域限定提取与按文档类型预调的提取 profile

## 适用场景

- 从 PDF 中提取文本与图片用于下游处理
- 将 PDF 批量转换为 Markdown 供 LLM 使用
- 在多语言项目中嵌入 PDF 解析与编辑能力
- 通过 MCP server 让 AI 助手读取 PDF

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
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1208 --> 1260
    line [1212, 1215, 1216, 1219, 1220, 1224, 1223, 1224, 1225, 1226, 1228, 1230, 1231, 1234, 1236, 1243, 1245, 1247, 1248, 1249, 1253, 1256]
```

2026-11-26 1,212 → 2026-12-25 1,256（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ad43e1ea420b` · [字段定义](../../DATASET.md)*
