# M1dwix/opencode-gamedev-studio

⭐ 6 · PowerShell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/M1dwix/opencode-gamedev-studio) · 个人维护

**为游戏开发者一键配置 OpenCode 工作室（58 agent、38 技能、引擎 MCP 连接）**

在开源 OpenCode 之上的预制配置套件：安装脚本下载 Node.js、Git、Python、uv 与 OpenCode 本体，写入 58 个游戏开发角色 agent 与 38 个工作流技能，并通过 MCP 连接 Roblox Studio、Unreal、Unity、Godot、GameMaker 五个引擎。主 agent 负责任务分派：explore 先勘探项目，qa-lead 只读审计，lead-programmer 定向修复。套件本身不含 API key，需自备 OpenRouter key 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装器下载 Node.js/Git/Python/uv/OpenCode 并备份旧配置
- 58 个引擎专项 agent（Roblox/Unreal/Unity/Godot/GameMaker）与 38 个技能
- 通过 MCP 连接五个游戏引擎，配置默认禁用按需启用
- lead agent 分派子 agent：只读审计与『log→cause→fix→re-verify』修复循环

## 适用场景

- 在 Unity/Unreal/Godot 等项目中让 AI agent 完成任务并自行验证
- 零基础开发者一键搭好 OpenCode 的游戏开发环境
- 用免费 OpenRouter 模型或本地 Ollama 离线运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: A ready starter kit on top of the free, open-source **OpenCode**:
> L25: > This is **not** a fork of OpenCode and not a separate AI. It is settings,

## 星数曲线

```mermaid
xychart-beta
    title "M1dwix/opencode-gamedev-studio 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-09 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e58248c2022b` · [字段定义](../../DATASET.md)*
