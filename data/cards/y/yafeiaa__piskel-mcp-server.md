# yafeiaa/piskel-mcp-server

⭐ 39 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/yafeiaa/piskel-mcp-server) · [官网](https://yafeiaa.github.io/piskel-mcp-server/) · 个人维护 · 中文 README

**让 AI 助手经 MCP 协议创建与操作像素画的 Piskel 服务器**

基于 Model Context Protocol 的像素画服务器：把画笔、图层、动画帧、色板校验与导出封装为 80 余个 MCP 工具，供支持 MCP 的 AI 客户端调用。支持批量指令（一次最多 4096 条、原子生效）、场景清单导入、PNG/GIF 预览、色板门禁校验，以及 .piskel/.aseprite 工程互通与 Unity/Godot/Phaser 引擎图集、瓦片地图导出与批量换皮。README 明确全部示例不调用文生图模型，由模型生成绘制脚本、服务执行确定性像素操作。需 Node.js 18+ 本地构建，以 stdio 方式接入客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80+ 个 MCP 工具覆盖绘制、图层、动画、调色与引擎导出
- execute_batch 一次执行最多 4096 条指令，整批原子生效
- validate_asset 按尺寸/帧数/显式色板做门禁校验
- export_piskel/export_aseprite 互通，export_atlas/export_tilemap 直连游戏引擎

## 适用场景

- 让 AI 客户端按色板规范批量生成游戏素材包
- 为横版游戏导出去重瓦片地图与精灵图集
- 读取分层 .piskel/.aseprite 工程并做逐层迭代或批量换色
- 用 Node 脚本直接调用 SDK 生成动画与雪碧图

## 场景标签

 · 领域:游戏开发/创作工具

## 证据(README 行号)

> L16: Piskel MCP Server 通过 Model Context Protocol 把画笔、图层、动画帧、色板校验和引擎导出交给 AI 助手。**模型负责想清楚构图与规则，服务负责把每一步变成确定、可校验、可编辑的像素资产。*
> L69: 把下面的 stdio 配置放进支持 MCP 的 AI 客户端，将 `args` 换成构建产物的**绝对路径**：
> L94: - **互通与游戏引擎导出**：`export_piskel` / `import_piskel`、`export_aseprite` / `import_aseprite` 读写团队工程；`export_atlas`（带标签/帧

## 星数曲线

```mermaid
xychart-beta
    title "yafeiaa/piskel-mcp-server 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-26", "2026-12-30"]
    y-axis "stars" 17 --> 41
    line [19, 20, 35, 36, 37, 38, 39, 39]
```

2026-12-01 19 → 2026-12-30 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5646dd6e4b40` · [字段定义](../../DATASET.md)*
