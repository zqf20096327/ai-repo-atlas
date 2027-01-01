# viczx1/viczx-sculpt

⭐ 31 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/viczx1/viczx-sculpt) · 个人维护

**为 AI agent 与开发者提供的脚本式文本生成 3D 模型引擎**

用 Rust 编写的约 4 MB 3D 建模引擎：用户写少量脚本即可生成带 PBR 纹理、可绑定骨骼并支持动画的模型，导出 glTF/GLB、OBJ、STL、3MF、STEP、DXF 等格式，可在 Blender、Godot、Unity、Unreal、切片器与 CAD 工具中打开。内置 MCP server 供 Claude Code、Cursor 等 MCP 客户端调用（4 个工具），也可作为纯命令行工具独立使用；无需 GPU、无需安装 Blender。提供 Windows/macOS/Linux 预编译程序与 Rust 源码构建。限制：非交互式雕刻应用、骨骼绑定功能较简单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脚本转带纹理、骨骼与动画的 glTF 模型，导出 7 种以上格式
- 内置 MCP server，向 agent 提供 eval/inspect/tx/export 四个工具
- 程序化纹理：表达式、带遮罩的图层、照片投影烘焙进 UV
-  watertight 检查与 lint（浮动件、薄片、穿插检测）

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端直接生成游戏资产
- 写脚本批量产出可 3D 打印的 STL/3MF 模型
- 为 Godot/Unity 场景生成带材质与动画的角色道具
- 生成 STEP/DXF 供 CAD 流程使用的机械零件

## 场景标签

 · 领域:3D 建模/游戏开发工具

## 证据(README 行号)

> L9: engine, written in Rust, built for AI agents (it ships an MCP server) and for people who would rather describe a
> L101: viczx-sculpt ships an MCP server, so Claude Code, Cursor, Codex and other
> L116: Agents with a shell can skip MCP and run `viczx-sculpt spec` to read the language, then `viczx-sculpt eval`.

## 星数曲线

```mermaid
xychart-beta
    title "viczx1/viczx-sculpt 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 33
    line [6, 7, 15, 20, 22, 25, 28, 29, 30, 31, 31]
```

2026-12-16 6 → 2027-01-01 31（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7b8c889408e8` · [字段定义](../../DATASET.md)*
