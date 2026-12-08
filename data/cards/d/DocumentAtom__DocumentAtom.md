# DocumentAtom/DocumentAtom

⭐ 55 · C# · MIT · 推送 2026-11-18 · [GitHub](https://github.com/DocumentAtom/DocumentAtom) · 组织维护

**面向文本处理与 AI 管道的文档解析分块 .NET 库**

将输入文档拆解为组成单元（atoms）的 .NET 库，按 NuGet 元包组织为核心、文本处理器（CSV/JSON/XML/HTML/Markdown）与文档处理器（Word/Excel/PowerPoint/PDF/Image/OCR），另提供 Microsoft.Extensions.AI 集成包用于 RAG。服务端支持 11 种分块策略与 3 种重叠策略，按请求通过 JSON envelope 配置解析参数；内嵌图片 OCR 依赖宿主机安装 Tesseract v5。提供 REST 服务器、MCP server、仪表盘及 C#/TypeScript/Python SDK，并内置 OpenTelemetry 诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种服务端分块策略（FixedTokenCount/SentenceBased/RowWithHeaders 等）与 3 种重叠策略
- JSON envelope 支持按请求配置解析、OCR 与分块参数，无需服务端改动
- 提供 REST 服务器、MCP server 与 C#/TypeScript/Python 多语言 SDK
- 内置 .NET ActivitySource/Meter 诊断，兼容 OpenTelemetry 与 Prometheus 导出

## 适用场景

- 为 RAG 管道将 PDF、Word 等文档解析并分块为可嵌入片段
- 批量提取 CSV/JSON/HTML 等结构化文本中的层级内容
- 将文档处理能力通过 MCP server 接入 agent 客户端
- 需要表格行、键值对等结构化分块输出的向量存储前处理

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: DocumentAtom provides a light, fast library for breaking input documents into constituent parts (atoms), useful for 
> L5: DocumentAtom requires that Tesseract v5.0 be installed on the host. This is required as certain document types can h
> L104: |`ExtractAtomsFromImages`|`bool`|Enable OCR on embedded images (requires Tesseract on host)|
> L138: v3.0 introduces server-side chunking with 11 strategies. When enabled, each `Atom` in the response includes a `Chu

## 星数曲线

```mermaid
xychart-beta
    title "DocumentAtom/DocumentAtom 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-03", "2026-12-08"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-08 54 → 2026-12-08 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6d35a67a012a` · [字段定义](../../DATASET.md)*
