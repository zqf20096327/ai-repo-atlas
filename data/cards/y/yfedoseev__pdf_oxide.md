# yfedoseev/pdf_oxide

⭐ 1,256 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/yfedoseev/pdf_oxide) · [官网](https://oxide.fyi) · 个人维护

**Rust 核心 PDF 工具库，为 20 种语言提供文本/图像提取与 PDF 编辑**

以 Rust 为核心的 PDF 处理库，通过绑定支持 19 种语言（Python、Go、JS/TS、C#/.NET、Java 等），并提供 CLI 与 MCP server。功能覆盖文本提取、图像提取、markdown/HTML 转换、PDF 创建与编辑（注释、表单、书签）。README 给出在 3,830 个合规测试 PDF 上的性能与通过率数据，并说明该语料以小体积 PDF/A 固件为主、不代表真实文档场景，另附真实文档面板结果与五项注意事项。各语言经包管理器分发预编译包。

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

- Rust 核心 + 19 种语言绑定，另有 CLI 与 MCP server
- 文本/图像提取、markdown 与 HTML 转换、PDF 创建与编辑
- 在 3,830 个合规测试 PDF 上报告 100% 通过率
- MIT / Apache-2.0 双 SPDX 许可

## 适用场景

- 在 Python/Rust 项目中提取 PDF 文本、图像与表单字段
- 将 PDF 批量转换为 markdown 或 HTML
- 通过 CLI 合并、编辑 PDF 文档
- 为支持 MCP 的 AI 助手提供 PDF 读取工具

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1211 --> 1260
    line [1215, 1216, 1219, 1220, 1224, 1223, 1224, 1225, 1226, 1228, 1230, 1231, 1234, 1236, 1243, 1245, 1247, 1248, 1249, 1253, 1256, 1256]
```

2026-11-27 1,215 → 2026-12-26 1,256（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `07654fc3ea65` · [字段定义](../../DATASET.md)*
