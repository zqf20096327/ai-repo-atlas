# AmChuri/codesculpt

⭐ 4 · Rust · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/AmChuri/codesculpt) · [官网](https://amchuri.github.io/codesculpt/) · 个人维护

**面向 LLM agent 与创客的代码式 3D 建模 CLI 与 MCP 服务器**

用 Rust 编写的单二进制 3D 建模工具，输入 CodeSculpt-Pipe 短脚本，输出水密网格、GLB/STEP/STL/3MF、单文件 HTML 查看器、路径追踪渲染图与多色 Bambu/Orca 打印项目，并支持无头切片与打印可行性检查。面向两类用户：LLM coding agent（通过 codesculpt-mcp 服务器接入，文本进文本出、基准脚本 token 数低于 Blender bpy）与创客。README 附 58 个模型示例画廊、浏览器 playground 与安装脚本/npm 分发。为 Sculta（GPL-3.0）的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令同时产出 .bambu.3mf/.stl/.glb/.step/.html 查看器与渲染图
- 提供 codesculpt-mcp 服务器供 coding agent 调用，文本进文本出
- eval --print 打印可行性检查与 slice 无头调用 OrcaSlicer/Bambu Studio/PrusaSlicer
- README 提供基准数字：7 项打印任务 505 tokens（对比 Blender bpy 7,158）

## 适用场景

- 让 coding agent 通过 MCP 服务器生成可打印的 3D 零件脚本
- 写短脚本生成多色 Bambu/Orca 打印项目文件
- 从 SVG/照片轮廓或高度图生成浮雕与贴片模型
- 批量排列打印板并检查零件是否可打印

## 场景标签

 · 领域:3D 建模/制造工具

## 证据(README 行号)

> L22: **Code-first 3D modelling for LLM agents and makers: model, view, render and print.**
> L128: CodeSculpt is two programs: `codesculpt` (the command line) and `codesculpt-mcp` (the server your
> L106: |Slice it|`codesculpt slice x.sculpt [--printer P1S] [--filament PETG]`: runs OrcaSlicer, Bambu Studio or PrusaSli

## 星数曲线

```mermaid
xychart-beta
    title "AmChuri/codesculpt 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5cf0a1cf1cd9` · [字段定义](../../DATASET.md)*
