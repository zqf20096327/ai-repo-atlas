# ChanMeng666/archlang

⭐ 428 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 与编译器，AI 编写源码生成图纸**

ArchLang 是一个 MIT 开源 DSL 及编译器：将 `.arch` 文本源码编译为带尺寸标注的户型图，输出 SVG/DXF/PDF，并执行 lint 与几何校验（可达性、面积计算，错误以带代码的消息返回并附 AI 可应用的修复）。同一源码字节级可复现、可 diff，支持 `impact --lock` 查明变更影响范围。面向使用 coding agent（Claude Code、ChatGPT、Cursor、VS Code）或手写 DSL 的用户；限制：不含 BIM/IFC，非报批图纸，不读取图片，3D 预览由独立 archlang-3d 包提供。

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

- `.arch` 源码编译为 SVG/DXF/PDF 尺寸图纸，字节级可复现
- lint 与几何校验：可达性与面积计算，错误消息带代码与修复建议
- 提供 MCP 服务器（本地/托管）与 skills 安装入口供 coding agent 使用
- 3D 预览由独立 archlang-3d 包从同一文件挤出生成

## 适用场景

- 让 coding agent 从需求描述生成户型平面图
- 以文本形式版本化管理与 diff 户型设计
- 校验房间可达性与面积的正确性
- 导出 DXF 供 CAD 工作流使用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 52 --> 462
    line [86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428]
```

2026-11-19 86 → 2026-12-18 428（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `585a9cdcf064` · [字段定义](../../DATASET.md)*
