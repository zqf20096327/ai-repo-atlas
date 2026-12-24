# ChanMeng666/archlang

⭐ 463 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**给需要画户型图的人：AI 写 DSL 源码，编译器生成尺寸精确的平面图**

ArchLang 是一个开源（MIT）的户型图领域专用语言，将 `.arch` 源码编译为 SVG/PNG/DXF/PDF，带 lint 与几何校验（可达性、面积计算），同一文本输出逐字节相同。提供 npm 包与 CLI、MCP server、VS Code 扩展、浏览器 Playground 与 3D 预览包。典型工作流是让编码代理（如 Claude）根据简报写出源码，编译器绘制并返回带错误码的修正建议。限制：仅平面图核心，无 BIM/IFC，非报建图纸，不读取图像。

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

- .arch 源码编译为 SVG/PNG/DXF/PDF，带 lint 与几何校验
- 提供 MCP server 供 AI 客户端写入、编译、检查并修复图纸
- impact --lock 证明改动影响范围；输出可 diff、可复现
- 官方包含 3D 预览（GLB）、浏览器 web component、CJK 字体、VS Code 扩展

## 适用场景

- 让编码代理根据房间简报直接生成尺寸精确的户型图
- 用文本 diff 管理户型图改动并追踪影响范围
- 以 JavaScript 库形式读取面积等事实或注册自定义元素校验
- 在浏览器 Playground 中改一个数字立即重绘平面图

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L26: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 54 --> 500
    line [91, 92, 95, 96, 101, 116, 154, 286, 302, 312, 323, 382, 392, 396, 398, 399, 407, 416, 428, 443, 448, 455, 456, 457, 463]
```

2026-11-25 91 → 2026-12-24 463（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8e443f77a917` · [字段定义](../../DATASET.md)*
