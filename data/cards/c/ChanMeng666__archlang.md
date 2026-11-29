# ChanMeng666/archlang

⭐ 95 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 及编译器：AI 写代码，编译出精确尺寸图纸**

ArchLang 是开源（MIT）的户型图领域专用语言：将 `.arch` 源文件编译为 SVG/DXF/PDF/PNG 图纸，附带 lint 与几何校验（面积计算、房间可达性检查，错误带代码与修复提示）。设计为 LLM 可写：提供编码 agent 的 prompt、`context` 一键交付完整语言规范，以及托管与本地 MCP server、ChatGPT 应用、VS Code 插件与浏览器 Playground。限制：核心仅平面图，无 BIM/IFC，不读图像。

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

- .arch 源码编译为 SVG/DXF/PDF/PNG，带 lint 与几何校验
- 同一源文件可挤出 3D 预览（独立 archlang-3d 包，与平面图一致性校验）
- 提供 MCP server（托管与本地）、ChatGPT 应用、VS Code 插件、浏览器 Playground
- impact --lock 证明改动未影响其他部分，同源码输出逐字节一致

## 适用场景

- 用自然语言给编码 agent 下达户型需求，生成尺寸精确的平面图
- 修改一个数字后重绘并查看改动影响范围
- 在浏览器 Playground 中试用和编辑示例户型源码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L59: Limits: plan drawings in the core; no BIM or IFC, not permit drawings; it does not read images; clearances are advi

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 17 --> 102
    line [24, 26, 24, 33, 34, 35, 36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 95]
```

2026-10-27 24 → 2026-11-29 95（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `01bb59a74829` · [字段定义](../../DATASET.md)*
