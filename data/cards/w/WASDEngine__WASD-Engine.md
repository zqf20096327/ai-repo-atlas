# WASDEngine/WASD-Engine

⭐ 58 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**让 AI agent 驱动 Godot/Blender 自动开发完整游戏的开源 harness**

桌面应用形式的 agent harness：用户描述想做的游戏，由内置或自带的外部 agent 负责规划、写代码、生成模型/贴图/音乐/语音，并运行、试玩、调试后交付。底层使用 Godot 4（Unreal 可选），集成 Blender 3D 美术工具链，附带 56 个可由 agent 按需安装的游戏开发 add-on（地形、角色动画、物理、NPC 对话、UI、音频等）。提供版本历史、账号云备份、多人联机（玩家主机或专用服务器）与就近语音聊天。需 macOS 13+/Apple silicon 或 64 位 Windows。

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

- agent 全流程生成游戏：规划、编码、美术、音频、试玩自检
- 内置 AI 3D 美术（Blender）与 56 个按需安装的 Godot/Blender add-on
- 支持接入用户自有的外部 agent，也可用内置游戏开发 AI
- 版本历史自动保存、账号云备份、多人联机与语音聊天

## 适用场景

- 用一段描述让 agent 生成一个可玩的完整游戏
- 给已有付费订阅的 agent 接上游戏开发工具链
- 为生成的游戏添加最多 8 人联机与就近语音
- 自动产出带剪辑与解说的开发日志视频

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8:  to build complete games in a single open-source agent harness.
> L27: Describe the game you want. Your agent plans it, writes the code, makes the models, textures, music, voices, and so
> L30:  Godot 4 The game engine under the hood. Your agent runs, play-tests, and debugs your game, which speeds up every d

## 星数曲线

```mermaid
xychart-beta
    title "WASDEngine/WASD-Engine 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 61
    line [21, 26, 30, 31, 34, 35, 36, 37, 38, 39, 41, 45, 46, 48, 51, 52, 54, 55, 57, 58, 58]
```

2026-12-03 21 → 2027-01-01 58（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f019a9a754ac` · [字段定义](../../DATASET.md)*
