# ChanMeng666/archlang

⭐ 456 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL：AI 写源码，编译器生成带尺寸的 SVG/DXF/PDF 图纸**

ArchLang 是一个开源（MIT）的户型图领域专用语言：`.arch` 源码编译为 SVG/DXF/PDF 图纸，带 lint 与几何校验（房间可达性、面积按计算得出而非估算），同一文本字节级可复现，支持 `impact` 查看改动影响范围。面向建筑师/设计师与使用编码代理的开发者：官方提供 MCP server、skills、ChatGPT 应用与 VS Code 扩展，代理可经 `context` 命令一次性读取语言规范。限制：仅平面图核心，无 BIM/IFC，不出许可图纸，不读取图像，3D 预览由独立包提供且不含剖面/立面。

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

- .arch 源码编译为 SVG/PNG/DXF/PDF，含 lint、错误码与可应用的修复建议
- 面积与可达性为计算结果，同一文本字节级输出一致，`impact --lock` 证明未受改动影响
- 提供 MCP server、编码代理 prompt、ChatGPT 应用与 Playground 多种接入方式
- 发布经 tokenless OIDC 与 npm provenance（SLSA v1 证明）签名

## 适用场景

- 让编码代理根据一段需求描述直接生成带尺寸的户型平面图
- 修改图纸中一个数值，用编译器检查其余部分未被牵动
- 在浏览器 Playground 中改数字实时重绘并预览 3D
- 为图纸生成中/日/韩文字标签的 PDF/PNG 导出

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L91: |@chanmeng666/archlang-mcp|An MCP server, so an AI client can write, compile, check and fix plans.|`claude mcp add 

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 55 --> 492
    line [91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448, 455, 456]
```

2026-11-23 91 → 2026-12-22 456（+365）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9516defb59d5` · [字段定义](../../DATASET.md)*
