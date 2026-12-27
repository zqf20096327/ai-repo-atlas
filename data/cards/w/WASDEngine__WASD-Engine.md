# WASDEngine/WASD-Engine

⭐ 55 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**让 AI agent 驱动 Godot 与 Blender 自动开发完整游戏的开源 harness**

面向游戏创作者的桌面端 agent harness：用户用自然语言描述游戏，由接入的 AI agent 规划、编码、生成模型/贴图/音乐/语音/音效，并通过内嵌的 LibGodot 运行时自动运行与试玩来检查成品。内置 Godot 4、headless Blender（经 MCP server）与 56 个游戏开发 add-on，覆盖地形、角色动画、物理、NPC、UI、音频等环节；可通过 MCP 接入 Claude Code、Codex 等外部 agent，也提供自带的付费 AI 额度方案与游戏服务器托管、多平台导出发布功能。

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

- 桌面应用自动安装 Blender、MakeHuman、动画库与 Godot
- 56 个内置 add-on 覆盖环境、角色、物理、玩法、UI、音频
- LibGodot 运行时让 agent 读取截图/日志并发送输入做自动试玩
- 经 MCP 支持接入 Claude Code、Codex 等任意外部 agent

## 适用场景

- 用一段描述让 agent 生成并试玩完整 2D/3D 游戏
- 把现有 Claude Code 订阅接入游戏开发工具链
- 为生成的游戏添加最多 8 人联机与专用服务器
- 自动生成带视频剪辑的开发日志并发布到网页/Steam/itch.io

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  WASD Engine lets any AI agent use
> L8:  to build complete games in a single open-source agent harness.
> L172: - **A real game engine in the loop.** A patched LibGodot runtime runs each game in its own process. The agent read

## 星数曲线

```mermaid
xychart-beta
    title "WASDEngine/WASD-Engine 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 58
    line [14, 15, 17, 21, 26, 30, 31, 34, 35, 36, 37, 38, 39, 41, 45, 46, 48, 51, 52, 54, 54]
```

2026-11-28 14 → 2026-12-27 54（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8e33eb9b687d` · [字段定义](../../DATASET.md)*
