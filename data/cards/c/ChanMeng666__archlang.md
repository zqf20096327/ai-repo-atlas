# ChanMeng666/archlang

⭐ 490 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图即代码 DSL：AI 写源码，编译器生成尺寸精确图纸**

ArchLang 是一款 MIT 开源 DSL，将 `.arch` 源码编译为带尺寸标注的户型平面图（SVG/PNG/DXF/PDF），并执行 lint 与几何校验：房间面积与可达性为计算结果，错误带代码和可被 AI 应用的修复建议，`impact --lock` 证明改动未波及其余部分；同一源码字节级可复现、可 diff。通过 npm CLI 使用，另提供官方 MCP server（供 AI 客户端写图、编译、检查、修复）、VS Code 插件、浏览器 Playground、`<arch-plan>` Web 组件与 Markdown 站点构建插件。限制：不含 BIM/IFC，非报批图纸，不读图像，净距检查仅为建议性。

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

- `.arch` 源码编译为 SVG/PNG/DXF/PDF，带 lint 与几何校验
- 面积与可达性为计算值，输出字节级可复现
- 提供 MCP server 供 AI 客户端写、编译、检查并修复图纸
- 3D 预览由独立包从同一源码生成并与平面图互校

## 适用场景

- 让编码代理根据房间需求描述直接生成带尺寸的户型平面图
- 把户型源码放入仓库，CI 中编译为 SVG 供 README 或 PR 查看
- 在 Markdown 文档站点构建时渲染 arch 代码块为图纸
- 在浏览器 Playground 中改一个数字即时重绘平面图

## 场景标签

 · 领域:建筑设计工具/CAD

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L26: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L66: Limits: plan drawings in the core; no BIM or IFC, not permit drawings; it does not read images; clearances are advi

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b8676b2c5aab` · [字段定义](../../DATASET.md)*
