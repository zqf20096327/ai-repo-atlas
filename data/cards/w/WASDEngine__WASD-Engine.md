# WASDEngine/WASD-Engine

⭐ 48 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**AI agent 游戏开发 harness：整合 Godot/Blender 等供 agent 做完整游戏**

将 Godot 4、Blender、GIMP、SuperCollider 打包为单一桌面应用的 agent harness，内置 56 个游戏开发 add-on（地形、角色动画、物理、NPC、UI、音频等类别），agent 通过 MCP 服务器以 headless 方式调用这些工具，读取截图、日志与错误进行运行-测试-调试循环。支持接入用户已有的订阅 agent（Claude Code、Codex 等经 MCP 连接），提供玩家托管与按月付费的专用服务器两种多人模式，游戏可导出到 Windows/Mac/网页/Steam/移动端，每个项目为 Git 仓库。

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

- 捆绑 Godot/Blender/GIMP/SuperCollider 为 headless MCP 工具链
- 56 个内置 add-on 覆盖环境、角色、物理、玩法、UI、音频
- patched LibGodot 运行时使 agent 运行并试玩自己的游戏
- 支持 Claude Code/Codex 等任意 agent 经 MCP 接入

## 适用场景

- 用自然语言描述游戏，由 agent 完成代码、美术、音频到发布
- 为已有游戏一键添加最多 100 人在线与语音聊天
- 自动生成带解说与剪辑的开发日志视频
- 将游戏导出到 Steam、itch.io 或移动端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  into a single open-source agent harness, so any AI agent can build complete games.
> L159: Connect your existing subscription to WASD Engine for free using MCP. Claude Code, Codex, or any other agent gets 
> L176: - **A real game engine in the loop.** A patched LibGodot runtime runs each game in its own process. The agent read

## 星数曲线

```mermaid
xychart-beta
    title "WASDEngine/WASD-Engine 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 52
    line [5, 9, 10, 13, 14, 15, 17, 21, 26, 30, 31, 34, 35, 36, 37, 38, 39, 41, 45, 46, 48]
```

2026-11-21 5 → 2026-12-19 48（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `96dffc78eb1d` · [字段定义](../../DATASET.md)*
