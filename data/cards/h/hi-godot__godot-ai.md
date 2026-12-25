# hi-godot/godot-ai

⭐ 4,327 · GDScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hi-godot/godot-ai) · 组织维护

**把 MCP 客户端接入 Godot 编辑器的插件与服务器**

为 Godot 引擎提供的 MCP server 与编辑器插件：通过 Python 服务器（uv 运行）与 Godot 插件，将 Claude Code、Codex、Cursor 等 MCP 客户端连接到运行中的 Godot 编辑器，使客户端可构建场景、编辑 GDScript/C# 脚本、连接信号、运行测试。提供 Godot Asset Store 安装与手动解压安装，要求 Godot 4.7+，支持多编辑器会话管理与端口配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 客户端可直接操作 Godot 场景树、脚本、信号与测试
- 自动配置与修复客户端的 MCP 连接条目
- 多编辑器会话管理与并行 agent 的 session_id 支持
- 连接链路含签名校验、轮换凭据与仅本地 WebSocket 限制

## 适用场景

- 让 AI 客户端在 Godot 编辑器里代为搭建和修改场景
- 运行游戏场景测试并让 AI 解释失败原因
- 在多个编辑器/项目间管理 AI 客户端连接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Connect Claude Code, Codex, Cursor, or another MCP client
> L13: to your running Godot editor. Ask it to build a scene, edit a script, connect
> L129:   → Python server (authenticated HTTP)

## 星数曲线

```mermaid
xychart-beta
    title "hi-godot/godot-ai 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3643 --> 4389
    line [3705, 3716, 3733, 3740, 3746, 3790, 3840, 3860, 3890, 3928, 3952, 3966, 4015, 4036, 4056, 4074, 4097, 4126, 4144, 4180, 4194, 4207, 4222, 4241, 4267, 4303, 4327]
```

2026-11-26 3,705 → 2026-12-25 4,327（+622）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4ec00a42355b` · [字段定义](../../DATASET.md)*
