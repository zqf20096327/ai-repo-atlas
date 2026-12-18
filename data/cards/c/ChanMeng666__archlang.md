# ChanMeng666/archlang

⭐ 443 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 编译器：AI 写源码，编译出精确图纸**

开源（MIT）的户型平面 DSL，编译器把 .arch 文本源码编译为 SVG/PNG/DXF/PDF 图纸，并提供 lint、可达性与面积等几何校验，错误信息附带代码与可由 AI 应用的修复建议；同一文本每次输出字节级一致。面向开发者与设计相关用户，官方包含编译器 CLI、3D 预览、MCP 服务器、VS Code 扩展与 CJK 字体包；限制包括不含 BIM/IFFC、不读图像、非报审图纸，3D 预览不包含坡屋顶与剖面立面。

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

- .arch 文本源码编译为 SVG/PNG/DXF/PDF 图纸并带 lint 与几何校验
- 提供 MCP 服务器与 skills，使 AI 客户端可写、编译、检查并修复平面图
- impact --lock 显示改动影响范围，输出字节级可复现
- 附带 Playground、ChatGPT 应用与 claude.ai 连接器等免安装入口

## 适用场景

- 用自然语言让编程代理生成并迭代户型平面图
- 对户型文本源码做 lint 与可达性/面积校验
- 在浏览器 Playground 中改数字即时重绘平面
- 导出 DXF/PDF 用于后续绘图流程

## 场景标签

 · 领域:建筑设计/开发工具（DSL）

## 证据(README 行号)

> L3: # Floor plans as code.
> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L80: |@chanmeng666/archlang|The compiler and the `archlang` CLI: `.arch` source to SVG, PNG, DXF and PDF, with `describe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba39c5653dd9` · [字段定义](../../DATASET.md)*
