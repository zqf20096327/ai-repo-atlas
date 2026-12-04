# 3-03/minecraft-builder-mcp

⭐ 3 · Python · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/3-03/minecraft-builder-mcp) · 个人维护

**让 Claude/Codex 通过 MCP 在 Minecraft 世界里实时建造**

一个面向 Minecraft Java 版的 MCP 服务器：通过 RCON 向本地服务器发送命令，AI 可调用 fill/place_blocks/build_layers 等工具放方块、读取方块并渲染等轴预览图自查作品，还能写 datapack 小游戏并热重载，导出世界上传 Realms。服务器直接从已安装的游戏启动，自动探测 Java 与版本；支持 Claude Code、Claude Desktop 和 Codex 一键注册。捆绑一张程序生成的浮空岛地图 Sky Gardens。单机内置服务器无 RCON，不支持单机实时建造。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 RCON 发送服务器命令，单次调用放置数千方块
- 读取世界文件并渲染带材质预览图供 AI 自查
- build_layers 用 ASCII 图层一次建整栋建筑，支持脚本化地形生成
-  datapack 小游戏编写与 /reload 热重载

## 适用场景

- 用自然语言让 AI 在 Minecraft 里搭建灯塔、桥、竞技场
- 让 AI 生成程序化地形（岛屿、山脉、森林）
- 让 AI 写小游戏 datapack 边玩边更新
- 本地建好世界后上传到 Realms

## 场景标签

 · 领域:游戏/AI 工具集成

## 证据(README 行号)

> L3: **Let Claude or Codex build in your Minecraft world — live, while you watch.**
> L54: - **MCP** (Model Context Protocol) gives the AI tools — "place blocks", "where is the player",
> L66: 3. One of: **Claude Code**, **Claude Desktop**, or **Codex**.

## 星数曲线

```mermaid
xychart-beta
    title "3-03/minecraft-builder-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `365ae455586a` · [字段定义](../../DATASET.md)*
