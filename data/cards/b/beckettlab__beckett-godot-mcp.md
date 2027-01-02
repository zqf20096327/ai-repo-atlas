# beckettlab/beckett-godot-mcp

⭐ 58 · GDScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/beckettlab/beckett-godot-mcp) · [官网](https://beckettlabs.itch.io/beckett-godot-mcp) · 组织维护

**嵌入 Godot 编辑器的 MCP 服务器：让 AI agent 检查、编写、运行并观察游戏**

以 GDScript EditorPlugin 形式嵌入 Godot 4 编辑器的 MCP 服务器，无 Node/Python 桥接进程。AI agent 经 HTTP/JSON-RPC 调用 57 个反射通用工具，覆盖检查、编写、运行、观察循环：读写场景节点、validate-before-write 的 GDScript/C# 脚本检查、运行游戏后截图、读取实时场景树、轮询性能监控与日志。经 EditorUndoRedoManager 提供可撤销编辑，本地localhost安全限制。免费 MIT Lite 版与付费 $15 Full 版（AI 驱动输入做自动游玩测试，93 工具+54 知识包）构成商业分层。要求 Godot 4.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 sidecar：插件本身即 MCP 服务器，无需 Node.js
- 57 个反射通用工具经 ClassDB 覆盖任意 Godot 类
- AI 可截图运行中的游戏并读取实时场景树与日志
- validate-before-write 拒绝无法编译的脚本写入

## 适用场景

- 让 Claude Code 或 Cursor 直接在 Godot 编辑器里搭场景、写脚本
- AI 运行游戏后读截图与日志定位渲染或逻辑问题
- 为 C# Godot 项目提供 dotnet build 编译检查回路
- 用 batch_execute op=undo 回滚一次 agent 会话的全部改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **Beckett** is a **zero-sidecar** Model Context Protocol (MCP) server embedded directly in the **Godot 4** editor a
> L40: - **One-step install** — enabling the plugin auto-starts the server and writes `.mcp.json`, so `claude`/Cursor conn

## 星数曲线

```mermaid
xychart-beta
    title "beckettlab/beckett-godot-mcp 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 53 --> 59
    line [55, 54, 55, 56, 57, 58, 58]
```

2026-12-04 55 → 2027-01-02 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `449042e6635c` · [字段定义](../../DATASET.md)*
