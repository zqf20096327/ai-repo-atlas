# DemoMacro/office-open

⭐ 44 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/DemoMacro/office-open) · [官网](https://www.office-open.com/) · 组织维护 · 中文 README

**面向 AI agent 与代码调用的 Office 文档生成/解析/修补库**

TypeScript/JavaScript 库，从纯 JSON 或类型化 API 生成、解析并修补 Word/Excel/PowerPoint 文件，另支持读写 RTF、ODF（ODT/ODS/ODP）、CSV/TSV 及读取旧版 .doc/.xls/.ppt。不依赖 Microsoft Office，纯本地运行。AI 集成提供四种方式：Vercel AI SDK 工具定义、MCP server、可安装 Agent Skill、按需切片的 Draft-07 JSON Schema 以适配 LLM 上下文预算。主要版本为 0.x，破坏性 API 变更以 minor 版本发布，1.0 前接口持续演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成/解析/修补 .docx/.xlsx/.pptx，并读写 RTF、ODF、CSV/TSV 与旧版 .doc/.xls/.ppt
- 四种 AI 集成路径：AI SDK 工具、MCP server、Agent Skill、可切片 JSON Schema
- 覆盖 21 个 OOXML Transitional schema 的 2,273 元素与 1,969 属性，输出通过 XSD 校验
- 支持公式解析、重算与跨格式内容复制，运行于 Node/Deno/Bun/浏览器

## 适用场景

- 让 AI agent 通过工具调用直接产出合规的 Word/Excel/PPT 文件
- 在 Node.js 服务端从 JSON 数据批量生成办公文档
- 读取并修补已有 .docx/.pptx/.xlsx 做往返编辑
- 将 CSV/TSV 数据转换为 xlsx 报表

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: > AI-native Office documents for TypeScript and JavaScript.
> L12: > Create Word, Excel, PowerPoint, RTF, and OpenDocument files from plain JSON or fully typed APIs — generate, parse
> L124: ## AI Integration

## 星数曲线

```mermaid
xychart-beta
    title "DemoMacro/office-open 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 37 --> 45
    line [39, 38, 41, 42, 43, 42, 43, 44, 44]
```

2026-11-01 39 → 2026-12-04 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fa3ef33ccb0a` · [字段定义](../../DATASET.md)*
