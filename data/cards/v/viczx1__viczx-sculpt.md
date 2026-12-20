# viczx1/viczx-sculpt

⭐ 22 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/viczx1/viczx-sculpt) · 个人维护

**给 AI agent 与用户的文本转 3D 建模引擎**

一个约 4MB、Rust 编写的开源 3D 建模引擎，面向 AI agent（内置 MCP 服务器）和愿意用文字描述而非拖动顶点的用户。通过 limb/blend/paint 等脚本命令生成有机形体、程序化纹理、绑定与动画，导出 glTF/GLB、OBJ、STL、STEP 等格式。无需 GPU 与 Blender 安装；也提供 Windows/macOS/Linux 预编译程序与源码构建。自称是 Sculta 的 fork，补充其缺少的有机形体、纹理与绑定功能；无画笔与交互式视口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，提供 eval/inspect/tx/export 四个工具供 Claude Code、Cursor 等 MCP 客户端调用
- creature() 按既定比例生成猫/狗并按身体区域绘制毛色；paint() 以表达式或照片投影生成纹理
- 导出 glTF/GLB、OBJ、STL、3MF、STEP、DXF、SVG 与 .blend（经本地 Blender）
- 无需 GPU 与 Blender 安装；提供 40 种物理材质预设

## 适用场景

- 让 Claude Code/Cursor 等 agent 通过 MCP 用几行文字生成可导入引擎的 3D 模型
- 为游戏资产快速生成有机形体、纹理与绑定动画
- 生成可打开于 Blender、切片器与 CAD 工具的 STL/STEP 等格式文件

## 场景标签

 · 领域:3D 建模/生成工具

## 证据(README 行号)

> L1: # viczx-sculpt: text-to-3D modelling engine for AI agents
> L4: engine, written in Rust, built for AI agents (it ships an MCP server) and for people who would rather describe a
> L89: viczx-sculpt ships an MCP server, so Claude Code, Cursor, Codex and other

## 星数曲线

```mermaid
xychart-beta
    title "viczx1/viczx-sculpt 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 5 --> 23
    line [6, 7, 15, 20, 22]
```

2026-12-16 6 → 2026-12-20 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e24803c18866` · [字段定义](../../DATASET.md)*
