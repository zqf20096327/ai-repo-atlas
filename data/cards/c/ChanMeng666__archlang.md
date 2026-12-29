# ChanMeng666/archlang

⭐ 473 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护 · 中文 README

**给建筑师与开发者用 DSL+AI 生成带尺寸的平面图**

ArchLang 是 MIT 许可的户型图 DSL：编译器将 .arch 文本源编译为 SVG/DXF/PDF 图纸，附带 lint、几何校验、可达性与面积计算，同名文件字节级可复现，支持 impact 差异分析。配套官方包包括编译器 CLI、3D 预览、MCP 服务器、网页组件、Markdown 站点插件、CJK 字体与 VS Code 扩展。核心限制：无 BIM/IFC，非报批图纸，不读取图像，净距检查仅为建议性。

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

- .arch 文本源编译为 SVG/PNG/DXF/PDF，含 lint、describe 与自动修复建议
- 面积与可达性为计算结果而非估算，输出字节级可复现
- 提供 MCP 服务器，AI 客户端可写、编译、检查并修复平面图
- 官方 3D 预览包从同一 .arch 源挤出并与平面图一致性校验

## 适用场景

- 用编码 Agent 从需求简报直接生成户型平面图
- 在 Markdown 文档站点或 GitHub Actions 中按源码渲染图纸
- 在浏览器 Playground 中改数字即时重绘并检查房间连通性

## 场景标签

 · 领域:建筑图纸/DSL 工具链

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L102: |@chanmeng666/archlang-mcp|An MCP server, so an AI client can write, compile, check and fix plans.|`claude mcp add

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 59 --> 510
    line [96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448, 455, 456, 457, 463, 466, 469, 470, 473, 473]
```

2026-11-30 96 → 2026-12-29 473（+377）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dec3fafa8ca7` · [字段定义](../../DATASET.md)*
