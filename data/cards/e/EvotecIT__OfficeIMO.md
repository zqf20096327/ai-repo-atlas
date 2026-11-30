# EvotecIT/OfficeIMO

⭐ 750 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/EvotecIT/OfficeIMO) · [官网](https://officeimo.com/) · 个人维护

**无需 MS Office 的 .NET Office/PDF 文档读写转换库**

以托管代码实现 Word、Excel、PowerPoint、PDF 等 95 种格式的创建、读取、编辑、转换，共 342 条转换路由，转换结果附带丢失内容报告。不需要 Microsoft Office 或 COM，无原生依赖，可在 Windows/macOS/Linux、容器与构建代理运行，支持 NativeAOT 与 WebAssembly。使用方式包括 NuGet 分格式包、PowerShell 模块、officeimo CLI、MCP 服务器、桌面应用与浏览器工具；文档可读入带来源位置的文本块供检索或 AI 管线使用，并提供隐藏数据移除与签名功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 95 种格式、342 条转换路由，转换返回丢失内容报告
- 无需 Microsoft Office 与 COM，支持 NativeAOT 和 WebAssembly
- MCP 服务器模式供 AI agent 调用读取、搜索与转换
- 读取器输出带来源位置的文本/表格/元数据分块

## 适用场景

- 在 .NET 应用中生成和编辑 Word/Excel/PPT 文档
- 批量把 Office 文档转换为 PDF 等格式并审计丢失内容
- 为检索或 AI 管线抽取文档文本与分块
- 在终端或 CI 任务中用 CLI 处理文档转换

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: OfficeIMO creates, edits, reads and converts Word, Excel, PowerPoint and PDF files, plus Visio, Project, Access, Ope
> L78: `OfficeDocumentReader` from OfficeIMO.Reader.All reads any supported format into text, tables, metadata and chunks 

## 星数曲线

```mermaid
xychart-beta
    title "EvotecIT/OfficeIMO 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 622 --> 761
    line [643, 644, 645, 647, 648, 633, 666, 683, 686, 689, 691, 696, 706, 713, 714, 718, 719, 721, 722, 725, 731, 743, 749, 750, 750]
```

2026-10-28 643 → 2026-11-30 750（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `77e2058dda54` · [字段定义](../../DATASET.md)*
