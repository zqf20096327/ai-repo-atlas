# youichi-uda/godot-mcp-pro

⭐ 658 · GDScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/youichi-uda/godot-mcp-pro) · [官网](https://godot-mcp.abyo.net/) · 个人维护 · 中文 README

**让 AI 助手操作 Godot 4 编辑器建场景、写脚本、试玩的 MCP 服务器**

通过 MCP 协议将 AI 编程助手接入 Godot 4 编辑器：AI 可构建场景、读写脚本、运行游戏，并支持录制 bug 输入序列、修复后按固定时间步与随机种子重放验证。架构为 AI 助手经 stdio/MCP 连 Node.js 服务器，再经 WebSocket 连编辑器插件。仓库本身仅含免费的 MIT 编辑器插件；连接 AI 客户端所需的 Node.js MCP 服务器以一次性付费包分发（含预构建 JS、安装脚本与文档）。支持 Windows/macOS/Linux，需 Godot 4.4+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 203 个 MCP 工具，按客户端上下文限制提供 Full/Code/3D/Lite/Minimal 五种模式
- bug 录制与重放：记录键鼠/触控/手柄事件，修复后同输入重放并给出通过与否判定
- 损坏引用检测与修复：列出候选替换、diff 预览、备份后才写入
- 除 MCP 外提供 CLI（cli.js）与 HTTP 传输（端口 8001）访问同一组功能

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端在 Godot 编辑器内直接开发游戏
- AI 试玩游戏、自动发现并复现 bug、修复后验证
- 检测并修复文件移动导致的场景引用损坏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Premium MCP (Model Context Protocol) server for AI-powered Godot game development. Your AI assistant works in your o
> L23: AI Assistant ←—stdio/MCP—→ Node.js Server ←—WebSocket:6505—→ Godot Editor Plugin
> L36: > ⚠️ **This public repo only contains the free Godot addon/plugin.** The MCP server (Node.js, required to connect A

## 星数曲线

```mermaid
xychart-beta
    title "youichi-uda/godot-mcp-pro 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 646 --> 659
    line [647, 648, 649, 650, 651, 650, 649, 650, 652, 653, 656, 658]
```

2026-11-18 647 → 2026-12-17 658（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a32e39f79e9a` · [字段定义](../../DATASET.md)*
