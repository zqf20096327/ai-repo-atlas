# ChanMeng666/archlang

⭐ 490 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护 · 中文 README

**给建筑师/开发者的户型图 DSL：AI 写代码，编译器出图**

ArchLang 是一个将 .arch 源文件编译为 SVG/DXF/PDF 户型平面图的开源 DSL（MIT），带 lint 与几何校验：面积与可达性由编译器计算，错误以错误码+修复建议返回，同源文本字节级可复现，支持 impact 分析改动影响范围。官方提供编译器 CLI、3D 预览包、MCP server、VS Code 扩展、Web 组件与 Markdown 构建插件；典型用法是通过编码 agent/MCP 由 AI 撰写源码，也可在 playground 中无安装试用。限制：仅平面图核心，无 BIM/IFFC、非许可图纸、不读取图像。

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

- .arch 源编译为 SVG/PNG/DXF/PDF，含 lint 与几何校验
- MCP server 使 AI 客户端可写、编译、检查并修复户型图
- 错误以错误码+可应用修复返回，expect 指令可记录有意保留的警告
- 同一源文件支持 3D 预览（GLB）并经一致性校验

## 适用场景

- 从房间需求简述让编码 agent 生成带尺寸标注的户型图
- 在 Markdown 文档站/GitHub 仓库中以代码形式维护并自动绘制平面图
- 将现场卷尺测量直接写成墙体/门窗定位源码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L105: |@chanmeng666/archlang-mcp|An MCP server, so an AI client can write, compile, check and fix plans.|`claude mcp add
> L68: Limits: plan drawings in the core; no BIM or IFC, not permit drawings; it does not read images; clearances are advi

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 63 --> 528
    line [101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448, 455, 456, 457, 463, 466, 469, 470, 473, 490, 490]
```

2026-12-02 101 → 2026-12-31 490（+389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3e538c06d922` · [字段定义](../../DATASET.md)*
