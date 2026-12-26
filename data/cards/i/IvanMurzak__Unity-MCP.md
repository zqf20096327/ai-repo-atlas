# IvanMurzak/Unity-MCP

⭐ 4,894 · C# · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/IvanMurzak/Unity-MCP) · [官网](https://ai-game.dev) · 个人维护

**将 AI agent 接入 Unity 编辑器与运行游戏的 MCP 插件和 CLI**

Unity-MCP 通过 MCP 协议把 Claude Code、Codex、Cursor 等客户端连接到 Unity 编辑器与已构建的游戏：agent 可读写场景、prefab、资产与 C# 代码，运行 EditMode/PlayMode 测试并截图。工具经 MCP server 注册（默认 ai-game.dev Cloud 中继，或本地 gamedev-mcp-server）；提供 RQL 查询语言以减少调用与 token 用量；任意 C# 方法加 [AiTool] 特性即可成为工具；也可一键生成 Skills 代替 MCP。要求 Unity 2022.3+，支持 Windows/macOS/Linux。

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

- 任意 C# 方法加一个 [AiTool] 特性即成为 agent 可调用工具
- RQL 查询语言读写场景、对象、资产与设置（README 称可减少约 5× prompt token）
- 本地（127.0.0.1，无需账号）与 Cloud（ai-game.dev 中继）两种 server 部署方式
- 内置游戏运行时工具（opt-in：UNITY_MCP_RUNTIME）与可选 Unity 功能扩展包

## 适用场景

- 用自然语言让 agent 修改 Unity 场景、材质与 prefab
- 从终端或 CI 用 unity-mcp-cli 编译、运行测试、查询对象
- 在已构建的游戏内调试 NPC 逻辑与运行时状态
- 为团队项目配置 agent 与 Unity 的安全连接（token 鉴权）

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4685 --> 4913
    line [4704, 4710, 4716, 4725, 4746, 4760, 4775, 4786, 4790, 4798, 4802, 4821, 4826, 4832, 4838, 4843, 4848, 4855, 4865, 4869, 4872, 4876, 4882, 4886, 4887, 4892, 4894]
```

2026-11-27 4,704 → 2026-12-26 4,894（+190）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `00c6a7ae075e` · [字段定义](../../DATASET.md)*
