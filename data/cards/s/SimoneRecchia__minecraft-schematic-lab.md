# SimoneRecchia/minecraft-schematic-lab

⭐ 11 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/SimoneRecchia/minecraft-schematic-lab) · 个人维护

**给 Minecraft 玩家的 AI 建筑插件：描述即生成建筑方案**

以 Claude Code 插件/Claude 桌面扩展（MCP）形式运行的 Minecraft 建筑工具：用户用自然语言描述要建的结构，Claude 依据内置专家建造指南生成 BuildSpec，可在浏览器 3D 查看器中带真实材质预览，并导出 WorldEdit `.schem`、Litematica `.litematic`、结构 `.nbt`、原版数据包或直接返回附带建筑的世界副本（原世界只读）。支持 1.8 至最新版本、红石模拟器按游戏机制跑测试、在本世界地形上就地建造。需 Claude Code 或 Claude 桌面应用；Windows 支持标注为新且未完全验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地存档（Java 1.8→最新）并在真实地形上建造，原世界只读不改动
- 内置红石模拟器：按游戏 tick 顺序、QC、活塞等机制运行声明式测试，Claude 修正到通过
- 浏览器 3D 查看器使用官方 Minecraft 材质，支持分层剖切、方块批注与逐 tick 回放
- 多种导出：Sponge v2/v3、MCEdit、Litematica、结构 NBT、原版数据包

## 适用场景

- 用一句话让 AI 在我的世界存档指定坐标建一座村庄
- 生成可粘贴的红石电路设计并先在模拟器里验证
- 导出 Litematica/WorldEdit 文件放入对应 mods 文件夹施工

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI builder for Minecraft.** Describe a build to Claude — a cottage, a fantasy castle on a floating
> L58: Requirements: macOS, Windows 10/11 or Linux, and Claude Code (terminal or desktop app) or the Claude

## 星数曲线

```mermaid
xychart-beta
    title "SimoneRecchia/minecraft-schematic-lab 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-25 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1aadf617454f` · [字段定义](../../DATASET.md)*
