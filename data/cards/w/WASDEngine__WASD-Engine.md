# WASDEngine/WASD-Engine

⭐ 52 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**让 AI agent 驱动 Godot 与 Blender 一体化开发游戏的开源 harness**

WASD Engine 是面向游戏开发的开源 agent harness：用户描述想做的游戏，接入的 agent 负责规划、写代码、生成模型/纹理/音频、运行试玩并交付。底层以 LibGodot 运行时按进程运行游戏、以 headless Blender 通过 MCP 服务建模，内置 56 个按需安装的 add-on 与游戏领域技能包，每个项目为 Git 仓库。提供 macOS/Windows 桌面应用，可通过 MCP 连接 Claude Code、Codex 等外部 agent，并含多人服务器与发布分发功能。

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

- 以 patched LibGodot 运行时让 agent 读截图/日志/错误并操作游戏（L172）
- Blender headless 通过 MCP server 供 agent 建模与检查（L173）
- 56 个覆盖地形/角色/物理/UI/音频的内置 add-on（L53、62-124）
- 支持玩家自托管与专用服务器两种多人模式及语音聊天（L138-142）

## 适用场景

- 用一句描述让 agent 从零生成并试玩一个完整游戏
- 把已有订阅的 agent（Claude Code/Codex 等）接入游戏开发工具链
- 为生成的游戏添加多人联机、Steam/手机/网页多端发布
- 自动生成带视频剪辑的开发日志（devlog）

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  WASD Engine lets any AI agent use
> L8:  to build complete games in a single open-source agent harness.
> L154: Connect your existing subscription to WASD Engine for free using MCP. Claude Code, Codex, or any other agent gets 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `20896c111bd5` · [字段定义](../../DATASET.md)*
