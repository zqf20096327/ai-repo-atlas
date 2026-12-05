# ChanMeng666/archlang

⭐ 286 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ChanMeng666/archlang) · [官网](https://archlang.uk/) · 个人维护

**户型图 DSL 编译器：AI 写 .arch 源码，编译出精确尺寸图纸**

ArchLang 是一款开源（MIT）的户型 DSL，将 .arch 源文件编译为 SVG/DXF/PDF 图纸，附带 lint 与几何校验；面积与可达性为计算得出而非估算，同一文本输出逐字节一致。面向希望用编码代理生成户型图的人：提供 npm 安装、MCP 服务器（本地/托管）、ChatGPT 应用、VS Code 插件与浏览器 Playground。限制包括仅支持平面图纸、无 BIM/IFFC、不读取图像，3D 预览由独立的 archlang-3d 包从同一文件挤出生成。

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

- .arch 编译为 SVG/DXF/PDF，含 lint 与几何校验
- 面积与可达性计算得出，同文本逐字节复现输出
- 提供 MCP 服务器、ChatGPT 应用、VS Code 插件与 Playground
- impact --lock 可证明未受改动影响的部分

## 适用场景

- 让编码代理根据文字需求生成带尺寸的户型图
- 修改一个数字后重绘并获知哪些部分被改动
- 浏览器中试用 Playground 快速查看示例平面

## 场景标签

 · 领域:建筑/CAD 工具

## 证据(README 行号)

> L5: ArchLang is an open-source (MIT) DSL for floor plans that compiles `.arch` source to SVG/DXF/PDF with linting and ge
> L24: Or add the MCP server: `claude mcp add --transport http archlang https://mcp.archlang.uk/mcp` (locally, `claude mcp
> L83:  ArchCanvas is a hosted app built on ArchLang. Maintained by Chan Meng, a single maintainer; written with AI coding

## 星数曲线

```mermaid
xychart-beta
    title "ChanMeng666/archlang 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 312
    line [26, 24, 33, 34, 35, 36, 38, 64, 81, 83, 86, 88, 89, 90, 91, 92, 95, 96, 101, 116, 154, 286]
```

2026-11-02 26 → 2026-12-05 286（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1723e956ed40` · [字段定义](../../DATASET.md)*
