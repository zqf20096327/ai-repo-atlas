# StevenLiu-95/MayaAgent

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/StevenLiu-95/MayaAgent) · 个人维护 · 中文 README

**面向 Maya 游戏开发管线的自然语言 AI Agent 助手**

以 Maya 插件形式运行的 AI Agent，通过自然语言驱动建模、UV、绑骨蒙皮、动画、材质、灯光与导出等流程。内置 258 个工具（21 类），LLM 负责规划并调用工具、流式回写结果；支持 Agent/Ask/Plan 三种模式、分层工具暴露、检查点回退与整轮 Undo 等安全机制，并兼容 SKILL.md 技能包。需在 Autodesk Maya 2020–2026 内使用，Windows 提供图形安装器，也支持脚本与拖入式安装；多会话随场景文件保存。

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

- 258 个内置工具覆盖场景/建模/UV/绑骨/动画/材质/灯光/导出
- 15 种模板骨架一键自动绑骨，不依赖 AdvancedSkeleton
- 接入 Meshy/Tripo/腾讯混元3D 云端生成并导入 Maya
- MCP 可在 Cursor/VS Code/Claude Desktop 中调用同一套工具

## 适用场景

- 用自然语言完成游戏资产的建模、UV 与绑骨流程
- 用云端文生图/文生 3D 生成资产并自动对齐导入 Maya
- 在 IDE 中通过 MCP 远程驱动当前 Maya 会话
- 检查点回退，AI 误操作后恢复场景

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **v2.0.0** — 面向 **Autodesk Maya 游戏开发管线** 的 AI Agent：用自然语言驱动建模、UV、绑骨蒙皮、动画、材质、灯光与导出。内置 **258 个工具 / 21 个类别**，支持 **15 家*
> L9: |**工具调用 Agent**|258 个内置工具（21 个类别）；LLM 规划 → 执行 → 流式回写；单轮可多步工具（默认最多 30 轮，设置里可调至 100）|
> L28: |**MCP**|Cursor / VS Code / Claude Desktop 经 MCP 调用**同一套** Maya 工具，或远程驱动 `mayaagent_chat` 完整 Agent 循环；本地 HTTP 桥仅监听 

## 星数曲线

```mermaid
xychart-beta
    title "StevenLiu-95/MayaAgent 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-25 21 → 2026-12-24 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c194c6509edd` · [字段定义](../../DATASET.md)*
