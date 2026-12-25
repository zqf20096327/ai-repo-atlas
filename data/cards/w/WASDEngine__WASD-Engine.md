# WASDEngine/WASD-Engine

⭐ 52 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**游戏开发者的 Agent 工具套件：让 AI 端到端构建并发布完整游戏**

将 Godot 4 与 Blender 打包为单一 agent harness，桌面应用支持 macOS 与 Windows。用户描述想做的游戏，由接入的 AI agent 规划、写代码、生成模型/贴图/音乐/语音/音效，并通过运行游戏（读取截图、日志与错误）自查迭代。内置 56 个按需安装的插件覆盖地形、角色动画、物理、NPC、UI、音频等环节；支持经 MCP 接入自有订阅的 agent， multiplayer 提供玩家主机与专用服务器两种模式，导出覆盖 Windows/Mac 应用、Web、Steam 与移动端。免费档开源，另有按月订阅档位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 Godot 4 与 Blender（headless 经 MCP 服务），agent 在循环中运行、playtest、调试游戏
- 56 个内置插件覆盖环境、角色动画、物理、玩法 NPC、UI 与音频
- 经 MCP 兼容 Claude Code、Codex 等任意 agent，可接入自有订阅
- 游戏导出到自有页面、Steam、itch.io 及 Android/iOS，支持 OTA 更新

## 适用场景

- 从一句描述让 agent 一次性生成可玩的完整游戏
- 为已有游戏一键加入多人联机与专用服务器
- 自动生成带旁白配乐的开发日志视频
- 将游戏发布到 Web、Steam 或移动端多个平台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8:  into a single open-source agent harness, so any AI agent can build complete games.
> L22: Describe the game you want. Your agent plans it, writes the code, makes the models, textures, music, voices, and so
> L151: Connect your existing subscription to WASD Engine for free using MCP. Claude Code, Codex, or any other agent gets 

## 星数曲线

```mermaid
xychart-beta
    title "WASDEngine/WASD-Engine 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 56
    line [10, 13, 14, 15, 17, 21, 26, 30, 31, 34, 35, 36, 37, 38, 39, 41, 45, 46, 48, 51, 52, 52]
```

2026-11-26 10 → 2026-12-25 52（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `469900e114fb` · [字段定义](../../DATASET.md)*
