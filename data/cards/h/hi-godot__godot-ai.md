# hi-godot/godot-ai

⭐ 4,442 · GDScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/hi-godot/godot-ai) · 组织维护

**把 MCP 客户端接入 Godot 编辑器的插件与服务器**

由插件与 Python MCP 服务器组成的 Godot 工具集：用户在运行中的 Godot 编辑器里连接 Claude Code、Codex、Cursor 等 MCP 客户端，通过对话构建场景、编辑 GDScript/C# 脚本、连接信号、运行测试。安装路径为 Godot Asset Store 或解压插件 zip，Python 服务器经 uv 运行或由 dock 内 Set Up for Me 自动下载。要求 Godot 4.7+，连接采用带轮换凭据的本地 HTTP/WebSocket。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议在编辑器内执行场景搭建、脚本编辑、信号连接与测试运行
- dock 内自动配置/修复多个客户端的 MCP 条目，支持多编辑器会话管理
- 连接链路为 stdio → 认证 HTTP → 本地认证 WebSocket，更新器校验发布签名
- 支持 GDScript 语法检查与 C# 文件写入/补丁

## 适用场景

- 用对话式 MCP 客户端在 Godot 中搭建与修改场景
- 让客户端运行场景测试套件并解释失败原因
- 在多个 Godot 编辑器与并行 agent 间管理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Connect Claude Code, Codex, Cursor, or another MCP client
> L41: 2. Install **Godot AI** from Godot's **Asset Store** tab. For a manual install,
> L105: Godot AI checks GDScript syntax, reloads scripts, and attaches them to nodes.

## 星数曲线

```mermaid
xychart-beta
    title "hi-godot/godot-ai 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3677 --> 4511
    line [3746, 3790, 3840, 3860, 3890, 3928, 3952, 3966, 4015, 4036, 4056, 4074, 4097, 4126, 4144, 4180, 4194, 4207, 4222, 4241, 4267, 4303, 4327, 4341, 4368, 4396, 4442]
```

2026-12-01 3,746 → 2026-12-30 4,442（+696）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e32c906bbde6` · [字段定义](../../DATASET.md)*
