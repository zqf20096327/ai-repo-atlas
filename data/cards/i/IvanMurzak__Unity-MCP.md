# IvanMurzak/Unity-MCP

⭐ 4,887 · C# · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/IvanMurzak/Unity-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**把 AI agent 接入 Unity 编辑器与运行中游戏的 MCP 插件与 CLI**

Unity-MCP 提供一个 Unity 包、一个 CLI（unity-mcp-cli）和可选扩展，使 Claude Code、Cursor、Copilot、Gemini 等 MCP 客户端能读取和修改 Unity 场景、prefab、资产与 C# 代码，运行 EditMode/PlayMode 测试并截图。核心机制包括 RQL 查询语言（按声明减少 token 与工具调用次数）、[AiTool] 属性将任意 C# 方法注册为工具、可一键生成的 Skills，以及本地（127.0.0.1，免账号）或云端（ai-game.dev 中继）两种服务器模式。要求 Unity 2022.3 或更新版本，支持 Windows/macOS/Linux。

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

- 任意 C# 方法经 [AiTool] 属性一行注册为工具
- RQL 查询语言读写场景、对象、资产与设置
- 本地（127.0.0.1 免账号）与云端中继两种服务器模式
- 生成的 Skills 与 MCP 两种接入方式可选

## 适用场景

- 让 AI agent 在 Unity 编辑器中创建/修改场景与 prefab
- 通过对话运行并修复 EditMode/PlayMode 测试
- 在编译后的游戏内调用自定义运行时工具做调试
- 在 CI 中用 CLI 安装插件、编译并运行测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **AI Game Developer** (Unity-MCP) connects your AI agent to Unity. Claude Code, Codex, Cursor, GitHub Copilot, Gemi
> L29: The plugin registers its tools with an MCP server; your agent calls them through that server. Instead of MCP tools,

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unity-MCP 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4671 --> 4906
    line [4690, 4698, 4704, 4710, 4716, 4725, 4746, 4760, 4775, 4786, 4790, 4798, 4802, 4821, 4826, 4832, 4838, 4843, 4848, 4855, 4865, 4869, 4872, 4876, 4882, 4886, 4887]
```

2026-11-25 4,690 → 2026-12-24 4,887（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e4ff121e00b` · [字段定义](../../DATASET.md)*
