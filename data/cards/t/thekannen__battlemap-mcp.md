# thekannen/battlemap-mcp

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/thekannen/battlemap-mcp) · [官网](https://knownframe.com/battlemap-mcp/) · 个人维护

**让 Claude 等 AI 助手用你已有素材搭建 Dungeondraft 战斗地图的 MCP 服务器**

本地运行的 MCP 服务器，作为 AI 客户端（Claude Desktop、Claude Code、Codex、OpenCode 等）与 Dungeondraft 之间的桥梁：助手可在用户打开的地图上执行搭建、检查、调整对象、放置阴影与门、按主题搜索素材、导出或重建 Universal VTT 文件等操作。自身不生成任何素材与美术内容，仅驱动用户已拥有的 Dungeondraft 资产，并需配合若干特定 mod（如 Unofficial Patch、Custom Snap Mod）才启用相应能力，部分步骤依赖 mod 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议让本地 AI 客户端直接操作打开中的 Dungeondraft 地图
- 识别并配合 7 个 Dungeondraft mod（网格放置、软阴影、主题搜索等）
- 支持导出/重建 Universal VTT（dd2vtt）文件
- 提供 uv/pip、.deb 包与 Claude 桌面扩展/插件多种安装途径

## 适用场景

- 从一段简短描述让 AI 搭建整张酒馆或商店地图
- 与 AI 协作规划遭遇战并布置房间陈设
- 仅凭 VTT 文件重建地图或完成繁琐的对象摆放

## 场景标签

 · 领域:游戏/桌面工具（TRPG 地图制作）

## 证据(README 行号)

> L3: An AI collaborator for your Dungeondraft maps: a local bridge that lets your AI assistant (Claude Desktop, Claude Co
> L13: This is a local automation layer for your own Dungeondraft map-making session. It does **not** generate original as

## 星数曲线

```mermaid
xychart-beta
    title "thekannen/battlemap-mcp 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-04 13 → 2027-01-02 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c5d002a7f2b2` · [字段定义](../../DATASET.md)*
