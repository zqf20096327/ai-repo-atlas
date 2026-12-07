# IvanMurzak/Unity-MCP

⭐ 4,798 · C# · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/IvanMurzak/Unity-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**把 AI agent 接入 Unity 编辑器与运行中游戏的 MCP 工具与 CLI**

Unity-MCP 通过 MCP 协议将 AI agent 连接到 Unity 编辑器和已构建的游戏：agent 可读写场景、prefab、资源与 C# 代码，运行 EditMode/PlayMode 测试并截图。提供 Unity 插件包、unity-mcp-cli 命令行工具与可选扩展包；任意 C# 方法可用 [AiTool] 特性注册为工具。服务器可走本地 127.0.0.1（免账号）或默认的 ai-game.dev 云端中继。要求 Unity 2022.3+，支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RQL 查询语言：一次调用读写场景、对象、资产与设置
- 任意 C# 方法通过 [AiTool] 特性一行代码注册为工具
- 本地（Custom，免账号）与云端（ai-game.dev）两种 MCP 服务器部署
- CLI 支持 install/open/query/compile/test，可用于终端与 CI

## 适用场景

- 让 agent 自动操作 Unity 编辑器：建场景、改材质、修 prefab
- 在终端或 CI 中编译、运行测试并查询场景对象
- 为游戏内 NPC 逻辑与实时调试注册自定义运行时工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **AI Game Developer** (Unity-MCP) connects your AI agent to Unity. Claude Code, Codex, Cursor, GitHub Copilot, Gemi
> L27:  An AI agent or unity-mcp-cli talks MCP to a server, ai-game.dev Cloud by default or a local gamedev-mcp-server, wh
> L29: The plugin registers its tools with an MCP server; your agent calls them through that server. Instead of MCP tools,

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unity-MCP 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4496 --> 4825
    line [4523, 4603, 4615, 4626, 4630, 4636, 4637, 4638, 4646, 4657, 4663, 4668, 4673, 4679, 4683, 4690, 4698, 4704, 4710, 4716, 4725, 4746, 4760, 4775, 4786, 4790, 4798]
```

2026-11-07 4,523 → 2026-12-07 4,798（+275）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2eacbd279fb8` · [字段定义](../../DATASET.md)*
