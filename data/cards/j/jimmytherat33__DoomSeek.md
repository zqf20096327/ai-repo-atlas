# jimmytherat33/DoomSeek

⭐ 14 · JavaScript · 推送 2026-12-07 · [GitHub](https://github.com/jimmytherat33/DoomSeek) · 个人维护

**在浏览器中运行 Doom 并支持 AI 自动寻路导航的游戏**

DoomSeek 将 Doom 引擎带入浏览器运行：用户加载自有 .wad 文件后即可游玩，无需安装或服务端，通过 zip 包内的本地 devserver 启动 GUI。除手动操作（WASD+鼠标）外，提供小地图面板：点击地图设置导航目标后由寻路系统自动移动（含门、平台、陷阱），并支持 kill/god/exit/武器赠送等开关。README 未描述使用机器学习模型或 LLM，AI 相关内容为关卡内的寻路与敌人 AI。当前为 Alpha 版本，需自备 WAD（Doom 游戏数据版权属权利人）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内运行 Doom，无安装/服务端/构建步骤
- 小地图面板点击设目标后自动寻路（含门、平台、陷阱）
- 寻路附带 kill/god/exit 等可切换选项
- 提供 minimap 显示怪物、物品与其他玩家位置

## 适用场景

- 加载自有 .wad 在浏览器中直接游玩 Doom
- 点击小地图让角色自动寻路到指定位置
- 使用自动导航通关 Doom 1 第一幕

## 场景标签

 · 领域:游戏

## 证据(README 行号)

> L73: - **Click** the minimap to set a navigation target — the player will pathfind there on its own (doors, platforms, t
> L7: Doom runs in your browser. No install, no server, no build step — just load your `.wad` and play.

## 星数曲线

```mermaid
xychart-beta
    title "jimmytherat33/DoomSeek 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 15
    line [3, 14, 14]
```

2026-12-09 3 → 2026-12-12 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e7e16d35bee0` · [字段定义](../../DATASET.md)*
