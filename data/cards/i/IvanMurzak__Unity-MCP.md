# IvanMurzak/Unity-MCP

⭐ 4,716 · C# · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/IvanMurzak/Unity-MCP) · [官网](https://ai-game.dev) · 个人维护 · 中文 README

**把 AI agent 连接到 Unity 编辑器和游戏的 MCP 工具与 CLI**

提供 Unity 包（com.ivanmurzak.unity.mcp）、CLI（unity-mcp-cli）与 MCP 服务器三层组件，让 Claude Code、Cursor、Copilot、Gemini 等 MCP 客户端读取和修改场景、prefab、资源与 C# 代码，运行 EditMode/PlayMode 测试并截图。核心机制：插件把工具注册到 MCP 服务器（本地 127.0.0.1 或 ai-game.dev 云），任意 C# 方法加 [AiTool] 特性即可成为工具，RQL 查询语言合并读写操作。要求 Unity 2022.3+，支持 Windows/macOS/Linux。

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

- 任意 C# 方法加 [AiTool] 特性即可注册为 agent 工具
- RQL 单一查询语言读写场景、对象、资产与设置
- CLI 支持安装插件、打开项目、编译、测试与 CI 集成
- 本地（无账户）与云（默认）两种 MCP 服务器部署模式

## 适用场景

- 用自然语言让 agent 修改 Unity 场景和 prefab
- 让 agent 运行测试并修复失败的用例
- 在构建出的游戏内调用工具做实时调试
- 在终端或 CI 中无头编译与测试 Unity 项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **AI Game Developer** (Unity-MCP) connects your AI agent to Unity. Claude Code, Codex, Cursor, GitHub Copilot, Gemi
> L27:  An AI agent or unity-mcp-cli talks MCP to a server, ai-game.dev Cloud by default or a local gamedev-mcp-server, wh
> L47: ✅ **Any agent** — Claude Code, Codex, Cursor, Copilot, Gemini and other MCP clients\

## 星数曲线

```mermaid
xychart-beta
    title "IvanMurzak/Unity-MCP 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 4504 --> 4735
    line [4534, 4536, 4545, 4551, 4555, 4562, 4565, 4523, 4603, 4615, 4626, 4630, 4636, 4637, 4638, 4646, 4657, 4663, 4668, 4673, 4679, 4683, 4690, 4698, 4704, 4710, 4716]
```

2026-10-27 4,534 → 2026-11-29 4,716（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2b1e716e16e8` · [字段定义](../../DATASET.md)*
