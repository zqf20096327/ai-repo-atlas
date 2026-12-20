# ChanMeng666/archlang

⭐ 448 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**面向 AI 编码代理的户型图 DSL 编译器**

ArchLang 是一个开源（MIT）的建筑户型图领域专用语言（DSL）：编译器将 `.arch` 文本源文件编译为 SVG/DXF/PDF 图纸，附带 lint 与几何校验（房间面积计算、可达性检查，错误以带代码的消息返回并常附可修复建议），输出可复现、可 diff。设计目标包含 LLM 可写性：提供 MCP 服务器、agent 提示模板与 `context` 命令供编码代理读写源码。核心不含 BIM/IFC、不读取图片、非许可图纸；3D 预览与 MEP 图纸由独立社区包提供。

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

- `.arch` 源文件编译为 SVG/PNG/DXF/PDF，同一源文件字节级可复现
- lint 与几何校验：面积计算、可达性检查，错误带代码与修复建议
- 提供 MCP 服务器与 `npx @chanmeng666/archlang context`，供 AI 编码代理写入与修正图纸
- 官方发布带 SLSA v1 来源证明（npm provenance）

## 适用场景

- 让编码代理根据文字需求生成带尺寸标注的户型平面图
- 以代码方式管理户型设计，变更后用 impact 查看影响范围
- 在浏览器 playground 中修改参数即时重绘并查看 3D 预览

## 场景标签

 · 领域:建筑/图纸工具/DSL

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L91: |@chanmeng666/archlang-mcp|An MCP server, so an AI client can write, compile, check and fix plans.|`claude mcp add 
> L67: Limits: plan drawings in the core; no BIM or IFC, not permit drawings; it does not read images; clearances are advi

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 54 --> 483
    line [89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448]
```

2026-11-21 89 → 2026-12-20 448（+359）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c246944698e4` · [字段定义](../../DATASET.md)*
