# WASDEngine/WASD-Engine

⭐ 58 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/WASDEngine/WASD-Engine) · [官网](https://wasdengine.com) · 组织维护

**让 AI agent 驱动 Godot/Blender 从描述生成完整游戏的 harness**

桌面端 harness：用户描述想做的游戏，AI agent 负责规划、写代码、生成模型/纹理/音乐/语音/音效，并运行、试玩、调试游戏后交付。底层引擎为 Godot 4，Unreal Engine 5.9 为可选替代（WASD 维护的 fork）；内置 56 个经过筛选的 Godot/Blender 插件，agent 按需安装并学习使用。桌面应用自动下载 Blender、MakeHuman 与所选引擎；使用内置游戏开发 AI 或接入用户已有的付费 agent。含自动 devlog、版本历史、云备份与多人游戏托管（免费玩家主机与付费专用服务器）。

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

- 单一直播流 agent 闭环：规划、编码、生成资产、试玩调试、交付
- Godot 4 为主引擎，Unreal Engine 5.9 fork 可选
- 56 个 Godot/Blender 插件按需自动安装，覆盖地形/角色/物理/玩法/UI/音频
- 自动 devlog 视频生成与每回合/5 分钟粒度的版本历史与云备份

## 适用场景

- 用自然语言让 agent 从零做出并交付一个完整游戏
- 已有付费 AI agent 的开发者接入自己习惯的模型做游戏开发
- 为游戏添加最多 8 人玩家主机联机或专用服务器多人模式
- 自动生成带旁白与配乐的开发日志视频用于发布

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  WASD Engine lets any AI agent use
> L27: Describe the game you want. Your agent plans it, writes the code, makes the models, textures, music, voices, and so
> L53: The Desktop app downloads Blender, MakeHuman, the animation libraries, and the engine you pick, so there is nothing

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0402f9618e64` · [字段定义](../../DATASET.md)*
