# ChanMeng666/archlang

⭐ 95 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 与编译器：AI 写 .arch 源码，编译出精确图纸**

ArchLang 是一个 MIT 开源的户型设计领域专用语言：编译器将 .arch 文本源码编译为 SVG/DXF/PDF/PNG，并附带 lint 与几何校验（房间可达性、面积计算、门洞在墙上等检查，报错带代码与修复建议）；同一源码可由独立包 archlang-3d 挤出 3D 预览。面向让编码 agent 生成图纸的工作流：提供 skills 安装命令、AGENTS.md、context 全量语言输出、本地与托管 MCP 服务器、ChatGPT 应用、claude.ai 连接器与 VS Code 插件。限制：无 BIM/IFC，非报批图纸，不读取图像，净空检查仅为建议性。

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

- .arch 源码确定性编译为 SVG/DXF/PDF/PNG，同源码同字节输出
- lint 与几何校验：可达性、面积计算，报错带代码与可应用的修复
- 同一 .arch 文件挤出 3D 预览并与平面图互检
- 面向 agent 的接入面：MCP 服务器、skills 安装、AGENTS.md、context 命令

## 适用场景

- 让编码 agent 根据文字需求生成并迭代户型平面图
- 以文本形式版本化、diff 户型设计并重现图纸
- 在浏览器 playground 中修改数字即时重绘并查看 3D 预览

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L26: - **ChatGPT, no install:** ArchLang app in ChatGPT, then ask, for example: "Draw a two-bedroom flat of about 75 m² 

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d924a1cba91e` · [字段定义](../../DATASET.md)*
