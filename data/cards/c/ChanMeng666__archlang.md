# ChanMeng666/archlang

⭐ 493 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**面向 AI agent 与开发者的户型图 DSL 编译器**

ArchLang 是一个户型图 DSL（.arch 文本文件）及其编译器：将简短文本编译为带精确尺寸的户型平面图，并做规则检查（如房间无入口类问题），输出 SVG、DXF、PDF、PNG，同一源文件可挤出 3D 预览（archlang-3d 包）。定位为 coding agent 可写的图纸格式：提供 MCP 服务器、spec.llm.md 上下文命令、VS Code 扩展、浏览器 Playground 与 JavaScript 库。限制：非报批图纸，不支持 BIM/IFC，不读取图像，净距仅作建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .arch 文本文件编译为带精确尺寸的户型图并自动检查问题（如无门房间）
- 导出 SVG、DXF、PDF、PNG，同一源文件可生成 3D 预览
- 提供 MCP 服务器、skills 安装命令与 spec.llm.md 供 AI agent 调用
- JavaScript 库、VS Code 扩展、浏览器 Playground 与 Markdown 嵌入多种使用方式

## 适用场景

- 让 AI agent 根据文字需求生成并检查户型图
- 房产管理中按房源文本文件批量导出 PDF/DXF 图纸
- 装修改造时基于实测尺寸在同一图纸上表达拆改
- 在文档或网站中从文本源重建一致的户型图

## 场景标签

 · 领域:建筑/CAD 工具

## 证据(README 行号)

> L5: **Floor plans your AI can write, and you can check.** ArchLang turns a short text file into a floor plan with exact 
> L103: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mc
> L154: Plan drawings in the core, not permit drawings. It does not read images. Clearances are advisory.

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 526
    line [154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448, 455, 456, 457, 463, 466, 469, 470, 473, 490, 493, 493]
```

2026-12-04 154 → 2027-01-02 493（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `99aec1799b45` · [字段定义](../../DATASET.md)*
