# ChanMeng666/archlang

⭐ 302 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**AI 可写的户型图 DSL：编译 .arch 生成尺寸精确的平面图**

ArchLang 是 MIT 开源的户型图领域专用语言：编译器读取 .arch 文本源码，输出 SVG/DXF/PDF/PNG 图纸，并做 lint 与几何校验（可达性、面积计算），错误以带代码的消息返回，常附 AI 可应用的修复建议；同一源码逐字节可复现，impact 命令显示修改影响范围。面向建筑师与使用编码代理的开发者；限制包括不支持 BIM/IFC、非报批图纸、不读取图像。提供 playground、npm 包、MCP 服务器、VS Code 扩展与 ChatGPT 应用。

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

- 编译 .arch 源码生成 SVG/DXF/PDF/PNG 图纸
- lint 与几何校验：面积计算、房间可达性检查，错误带代码与修复建议
- 同源码逐字节可复现，impact --lock 证明未变动部分
- 提供 MCP 服务器、skills 安装、ChatGPT 应用与浏览器 playground

## 适用场景

- 用编码代理从自然语言需求生成户型图并自动校验
- 修改一个数值后查看图纸哪些部分受影响
- 需要可 diff、可复现的文本化户型图源码管理

## 场景标签

 · 领域:建筑设计/CAD 工具

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L26: - **ChatGPT, no install:** ArchLang app in ChatGPT, then ask, for example: "Draw a two-bedroom flat of about 75 m² 

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 329
    line [24, 33, 34, 35, 36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302]
```

2026-11-06 24 → 2026-12-06 302（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eb3f17984a84` · [字段定义](../../DATASET.md)*
