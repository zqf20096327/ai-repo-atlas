# StevenLiu-95/MayaAgent

⭐ 28 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/StevenLiu-95/MayaAgent) · 个人维护 · 中文 README

**面向 Maya 游戏开发管线的 AI Agent，用自然语言驱动建模到导出全流程**

嵌入 Autodesk Maya 的 AI Agent 插件，覆盖场景、建模、UV、绑骨蒙皮、动画、材质、灯光与 FBX/OBJ/USD/ABC 导出，内置 258 个工具分 21 类。LLM 负责规划、执行器调用 Maya 工具并流式回写，支持 Agent/Ask/Plan 三种模式、检查点回退、整轮 Undo 与危险操作确认。支持 15 家模型服务商与 Meshy/Tripo/腾讯混元3D 云端生 3D，并可通过 MCP 在 Cursor/VS Code/Claude Desktop 中调用同一套工具。版本要求 Maya 2020–2026、Python 3.7+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 258 个内置工具覆盖 21 个类别，LLM 规划→执行→流式回写
- 15 种模板骨架自动绑骨 + SkinCage 蒙皮 + FK/IK 控制器
- Agent/Ask/Plan 模式切换与检查点回退、分支
- MCP 桥接 Cursor/VS Code/Claude Desktop 调用同一套工具

## 适用场景

- 在 Maya 里用对话完成游戏资产建模、UV 与绑骨
- 用 Meshy/Tripo/混元3D 生成模型并导入 Maya 对齐绑骨
- 在 Cursor/VS Code 中通过 MCP 远程驱动 Maya 会话
- 按 UE5 模板一键生成角色骨架并自动蒙皮

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **v2.0.2** — 面向 **Autodesk Maya 游戏开发管线** 的 AI Agent：用自然语言驱动建模、UV、绑骨蒙皮、动画、材质、灯光与导出。内置 **258 个工具 / 21 个类别**，支持 **15 家*
> L9: |**工具调用 Agent**|258 个内置工具（21 个类别）；LLM 规划 → 执行 → 流式回写；单轮可多步工具（默认最多 30 轮，设置里可调至 100）|

## 星数曲线

```mermaid
xychart-beta
    title "StevenLiu-95/MayaAgent 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 26, 27, 28, 28]
```

2026-12-04 21 → 2027-01-02 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `eb12a9ca94b9` · [字段定义](../../DATASET.md)*
