# ChanMeng666/archlang

⭐ 496 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**让 AI 写、人可检查的户型图 DSL：文本编译为尺寸精确的平面图**

ArchLang 是一种户型图领域专用语言及其编译器：从简短文本文件编译出带精确尺寸的平面图，并做合规检查（如房间无门、墙体不闭合），错误以消息形式返回供代码或 AI agent 处理。支持导出 SVG、DXF、PDF、PNG，提供浏览器 playground、JavaScript 库、VS Code 插件、Markdown 嵌入（arch-plan）与 MCP server，另由独立社区包提供 MEP 图纸、3D 预览等扩展。限制：非报审图纸、不支持 BIM/IFC、不读取图像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本→平面图编译，附带房间连通性等检查并以消息返回
- 导出 SVG、DXF、PDF、PNG（DXF 供 CAD 程序使用）
- 提供 MCP server、ChatGPT 应用、claude.ai connector 等 AI 接入方式
- 社区独立扩展包：MEP 图纸、3D 预览、tree-sitter 语法等

## 适用场景

- 让自己的应用或 AI agent 生成并校验户型图
- 房产管理中为每处房产导出 PDF/DXF 图纸
- 旧房测量与改造：现状、拆除、新建绘制在同一张图上
- 在网站、文档或 GitHub 仓库中由文本重建图纸

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **Floor plans your AI can write, and you can check.** ArchLang turns a short text file into a floor plan with exact 
> L23: - **Limit:** Your product decides the rooms and where they go; ArchLang draws and checks them.
> L103: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mc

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `83edcdef720b` · [字段定义](../../DATASET.md)*
