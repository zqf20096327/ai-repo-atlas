# ChanMeng666/archlang

⭐ 392 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**让 AI 编写 DSL 源码并编译出带尺寸户型图的开源工具**

ArchLang 是一个开源（MIT）的户型图 DSL，编译器把 .arch 文本源码编译为 SVG/DXF/PDF/PNG，并做 lint 与几何校验：房间面积与可达性为计算结果，错误以错误码与修复建议形式返回，同一文本输出逐字节一致的图纸。提供 playground、npm 包、VS Code 扩展、MCP 服务器与 ChatGPT 应用等入口；文档面向 agent 提供 context 命令。限制：核心仅平面图，不含 BIM/IFC、非报批图纸，不读取图像。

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

- .arch 源码编译为 SVG/DXF/PDF/PNG 图纸
- lint 与几何校验：可达性、面积计算，错误带错误码与修复建议
- impact --lock 显示修改影响范围，输出可 diff 可复现
- 提供 MCP 服务器、skills 安装与同源 3D 预览包 archlang-3d

## 适用场景

- 用编码 agent 从文字需求生成带尺寸的户型平面图
- 以文本管理户型设计并纳入版本控制与 diff
- 在浏览器 playground 中修改数字即时重绘平面图
- 校验户型图纸中房间连通性与开门位置错误

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L82:  ArchCanvas is a hosted app built on ArchLang. Maintained by Chan Meng, a single maintainer; written with AI coding

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1 --> 427
    line [36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392]
```

2026-11-13 36 → 2026-12-12 392（+356）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `61ddb9c6282f` · [字段定义](../../DATASET.md)*
