# WASDEngine/WASD-Engine

⭐ 48 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**让 AI agent 端到端开发游戏的桌面 harness**

将 Godot、Blender、GIMP、SuperCollider 打包进一个开源 agent harness，用户描述想做的游戏后，agent 规划、写代码、生成模型/贴图/音频并进行 play-test。内置 56 个游戏开发 add-on，经 MCP 接入 Claude Code、Codex 等外部 agent；每个项目是 Git 仓库，支持多人游戏服务器、多平台导出与自动生成的 devlog 视频。提供 macOS/Windows 桌面应用，也可从源码运行；免费层开源，付费层提供内置 AI 用量与专属服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 Godot/Blender/GIMP/SuperCollider 为无头 MCP 工具供 agent 调用
- 内置 56 个游戏开发 add-on，覆盖地形、角色、物理、玩法、UI、音频
- 经 MCP 接入自带订阅的外部 agent（Claude Code/Codex 等）
- 提供玩家托管与专属服务器两种多人模式，含语音聊天

## 适用场景

- 用自然语言描述并让 agent 一步步做出可玩的游戏
- 给已有订阅的编码 agent 配上游戏开发工具链
- 为做出的游戏一键导出桌面/网页/手机版本并提供多人服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  into a single open-source agent harness, so any AI agent can build complete games.
> L159: Connect your existing subscription to WASD Engine for free using MCP. Claude Code, Codex, or any other agent gets 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7a56421333f` · [字段定义](../../DATASET.md)*
