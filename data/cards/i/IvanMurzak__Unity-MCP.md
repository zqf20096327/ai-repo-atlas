# IvanMurzak/Unity-MCP

⭐ 4,886 · C# · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/IvanMurzak/Unity-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**把 AI agent 接入 Unity 编辑器与运行中游戏的 MCP 工具与 CLI**

由 Unity 包（com.ivanmurzak.unity.mcp）、命令行工具 unity-mcp-cli 和可选扩展组成，通过 MCP 协议让 AI agent 读取和修改 Unity 场景、prefab、资产与 C# 代码，运行 EditMode/PlayMode 测试并截图，还可在编译后的游戏内调用工具。提供本地（127.0.0.1）与 ai-game.dev 云两种服务器选项；内置 RQL 查询语言按声明减少 token 与工具调用次数；任意 C# 方法可经 [AiTool] 特性注册为工具。要求 Unity 2022.3+，支持 Windows/macOS/Linux。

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

- RQL 单一查询语言读取与修改场景、对象、资产和设置
- 任意 C# 方法通过 [AiTool] 特性行级注册为工具
- 本地与云（ai-game.dev）两种 MCP 服务器模式，均免费
- 提供编辑器工具与编译后游戏内运行时工具（UNITY_MCP_RUNTIME）

## 适用场景

- 让 Claude Code 等 MCP 客户端代为操作 Unity 场景与资产
- 通过自然语言让 agent 修复失败的 EditMode/PlayMode 测试
- 在终端或 CI 中用 CLI 完成查询、编译与测试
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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4663 --> 4906
    line [4683, 4690, 4698, 4704, 4710, 4716, 4725, 4746, 4760, 4775, 4786, 4790, 4798, 4802, 4821, 4826, 4832, 4838, 4843, 4848, 4855, 4865, 4869, 4872, 4876, 4882, 4886]
```

2026-11-24 4,683 → 2026-12-23 4,886（+203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ea29175a7cd4` · [字段定义](../../DATASET.md)*
