# WASDEngine/WASD-Engine

⭐ 45 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**面向游戏开发者的开源 AI agent 游戏开发套件**

将 Godot 4、Blender、GIMP、SuperCollider 打包为单一 agent harness：用户描述想要的游戏，agent 负责规划、写代码、生成模型/纹理/音乐/音效，并运行游戏自测。桌面版内置上述工具，无需额外安装；支持通过 MCP 接入 Claude Code、Codex 等外部 agent；游戏可导出到 Mac/Windows/浏览器/移动端，并提供最多 8 人联机的服务器托管。采用 Cordos 插件架构，每个能力均为插件；提供 Free/Pro/Max 订阅计划，模型调用经 WASD Engine 账户计费。源码运行需 Node.js 24.9+ 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 Godot 4/Blender/GIMP/SuperCollider，agent 全流程开发并 play-test 游戏
- 通过 MCP 服务器接入 Claude Code、Codex 等任意外部 agent
- 游戏项目内置 Git 仓库，支持 worktree 并行 Session
- 提供导出分发与最多 8 人玩家自host联机、每小时备份的专用服务器选项

## 适用场景

- 让 agent 从描述直接生成并迭代一个完整游戏
- 接入已有 Claude Code/Codex 订阅调用游戏开发工具
- 为小游戏发布桌面、浏览器与移动端版本并做联机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: WASD Engine bundles everything you need to build high-polish games in a single agent harness, so your agents can bu
> L95: Connect your existing subscription to WASD Engine for free using MCP. WASD Engine runs an MCP server on your comput

## 星数曲线

```mermaid
xychart-beta
    title "WASDEngine/WASD-Engine 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1 --> 49
    line [5, 9, 10, 13, 14, 15, 17, 21, 26, 30, 31, 34, 35, 36, 37, 38, 39, 41, 45, 45]
```

2026-11-21 5 → 2026-12-17 45（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `9d2a6ec79e7f` · [字段定义](../../DATASET.md)*
